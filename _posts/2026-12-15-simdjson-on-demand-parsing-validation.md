---
title: "simdjson 고속 JSON 파싱: On-Demand API의 성능·수명주기 함정"
description: "simdjson On-Demand API의 padding, 순방향 iteration, 값 수명주기, 오류 처리, parser 메모리 재사용과 실제 JSON 분포 벤치마크 기준을 정리한다."
author: heracles-jo
date: 2026-12-15 08:10:00 +0900
categories: [Developer Tools, Data Engineering]
tags: [simdjson, json-parsing, simd, cpp, performance-engineering]
image:
  path: https://heracles-jo.github.io/assets/img/posts/simdjson-on-demand-parsing-validation/cover.svg
  alt: "simdjson On-Demand JSON 파싱에서 padding, 순방향 iteration, 수명주기와 오류를 검증하는 구조"
---

JSON parser 교체는 benchmark 표에서 가장 빠른 라이브러리를 고르는 작업처럼 보인다. 실제 이식에서 더 어려운 문제는 API의 계산 모델이다. 기존 DOM 코드는 object와 string이 파싱 뒤 독립적으로 남는다고 가정하기 쉽다. simdjson On-Demand는 입력 buffer 위를 순방향으로 진행하며 요청한 값만 해석한다. 이 차이를 무시하면 코드는 컴파일되고 단위 테스트도 통과하지만, field 접근 순서나 buffer 재사용에 따라 production에서만 깨질 수 있다.

[simdjson/simdjson](https://github.com/simdjson/simdjson)은 SIMD와 단계화된 파싱으로 높은 JSON 처리량을 목표로 하는 C++ 라이브러리다. On-Demand API는 중간 DOM을 만들지 않고 필요한 값에 접근해 메모리와 지연을 줄인다. 성능의 대가는 명확하다. **입력 padding, parser와 buffer의 수명, 앞으로만 가는 iterator, 지연된 오류 검출**을 애플리케이션 코드가 계약으로 받아들여야 한다.

2026년 12월 19일 KST 확인 시점에 저장소는 약 2.49만 stars, Apache-2.0 라이선스였고, 최신 공개 릴리스는 12월 5일의 `v5.4.1`이었다. 릴리스 노트는 comma-delimited batch 재개 관련 수정처럼 streaming 경계의 세부 동작도 계속 바뀌고 있음을 보여 준다. 수치와 버전은 확인 시점의 공개 스냅샷이며, 특정 CPU와 데이터에서의 성능을 보증하지 않는다.

## padding은 여분의 null 문자가 아니라 읽기 가능 용량 계약이다

simdjson은 SIMD load를 안전하고 빠르게 수행하기 위해 입력 끝 뒤에 `SIMDJSON_PADDING`만큼 읽을 수 있는 공간을 요구한다. 현재 공식 API 문서는 이 값이 64 bytes라고 설명한다. 중요한 것은 JSON 뒤에 실제 문자를 덧붙이는 것이 아니라 **할당된 capacity가 length보다 충분히 크고 그 영역이 읽기 가능해야 한다**는 점이다.

![simdjson 입력 length, capacity, padding과 parser buffer의 수명 관계](https://heracles-jo.github.io/assets/img/posts/simdjson-on-demand-parsing-validation/buffer-lifetime.svg)
_그림 1. JSON의 논리적 길이와 할당 용량을 구분하고, document를 소비하는 동안 입력과 parser를 모두 유지해야 한다._

가장 안전한 시작은 `padded_string`, `_padded` literal 또는 C++17의 `padded_input`이다. 자체 network buffer나 arena를 쓰려면 `padded_string_view(data, length, capacity)`에 실제 capacity를 전달한다. `std::string_view`의 size만 보고 뒤 공간이 있다고 추측하면 안 된다. 메모리 매핑 파일은 mapping이 살아 있고 파일이 수정되지 않는 동안만 유효하다.

경계 테스트에는 정확히 length만 할당한 buffer, padding이 부족한 buffer, page 끝에 놓인 입력, 빈 문서, 매우 짧은 scalar, 큰 문서를 포함한다. AddressSanitizer·UndefinedBehaviorSanitizer와 guard page를 사용하면 우연히 인접 메모리가 읽혀 통과하는 오류를 드러낼 수 있다. [LZ4 압축 선택 글](/posts/lz4-compression-selection/)에서 output buffer와 frame 경계를 상위 계층 계약으로 봤듯, 고속 parser도 buffer 소유권을 API 바깥 문제로 미뤄 두지 말아야 한다.

## On-Demand는 DOM처럼 보여도 순방향 cursor다

공식 설계 문서는 On-Demand의 핵심 제한을 명확히 적는다. array·object iteration을 임의로 다시 시작할 수 없고 string·number value를 반복 파싱할 수 없다. object field lookup은 일부 순서 유연성을 제공하지만, 중첩 value를 보관한 채 부모에서 다음 field를 찾으면 이전 value가 더 이상 안전하지 않을 수 있다.

다음과 같은 코드 습관이 위험하다.

- `bids` array handle을 얻어 놓고 `asks`를 찾은 뒤 다시 `bids`를 순회
- 첫 pass에서 count하고 두 번째 pass에서 같은 array를 처리
- 임시 `ondemand::value`를 container에 저장해 나중에 사용
- helper 함수들이 같은 document를 서로 다른 순서로 탐색
- 오류 fallback에서 이미 성공적으로 소비한 value를 다른 type으로 다시 읽기

해결책은 API를 억지로 DOM처럼 쓰는 것이 아니다. 한 번의 순방향 pass에서 필요한 native value나 애플리케이션 구조체로 복사한다. 임의 접근과 반복 탐색이 실제 요구라면 simdjson DOM API나 다른 materialization 계층이 더 적합할 수 있다. 고속 API를 선택하고 중간 결과를 모두 복사해 복잡한 cache를 만들면 이득과 안전성을 둘 다 잃는다.

Debug build와 `SIMDJSON_DEVELOPMENT_CHECKS`는 out-of-order iteration 같은 오용을 찾는 데 유용하다. release benchmark 전에 debug fixture를 먼저 통과시켜야 한다. [PHP 8.5 업그레이드 검증](/posts/php85-upgrade-validation/)에서 deprecated API보다 암묵적 동작 변화를 찾는 것이 중요했듯, parser migration도 함수 이름 치환보다 호출 순서의 의미를 검토해야 한다.

## string_view의 수명은 parser와 입력 buffer에 묶인다

On-Demand가 반환하는 raw string view는 보통 입력 buffer를 참조한다. escaped string을 해제한 결과는 parser가 관리하는 string buffer를 사용할 수 있다. 어느 경우든 document, parser 또는 입력을 재사용한 뒤 view가 독립적으로 남는다고 가정하면 안 된다. 다음 request를 같은 buffer에 읽거나 같은 parser로 새 문서를 iterate하면 이전 view가 다른 내용을 가리킬 수 있다.

실무 규칙은 단순하게 잡는 편이 안전하다.

1. request 처리 범위 밖으로 값을 넘길 때는 소유하는 `std::string`으로 복사한다.
2. view를 반환하는 helper는 입력과 parser의 lifetime을 type·주석·테스트로 드러낸다.
3. async task나 queue에 `ondemand::value`, document, 임시 view를 전달하지 않는다.
4. parser pool에서는 한 parser가 동시에 두 document를 처리하지 않도록 소유권을 고정한다.
5. arena buffer를 재사용하기 전에 모든 consumer가 끝났는지 확인한다.

복사 비용이 아깝다면 모든 field를 복사하지 말고 장기 보관되는 값만 소유화한다. 예를 들어 request routing에 즉시 쓰는 integer와 enum은 native type으로 받고, log·cache·비동기 DB write로 넘어가는 문자열만 복사한다. 성능 최적화는 lifetime을 흐리는 것이 아니라 복사 범위를 측정해 줄이는 작업이다.

## 오류는 `iterate()` 호출 시점에 모두 나오지 않는다

On-Demand는 요청한 값을 그때 파싱하므로 `parser.iterate()`가 성공했다고 전체 JSON이 유효하다는 뜻이 아니다. 공식 문서도 “사용한 것을 검증하라”고 강조한다. 애플리케이션이 앞쪽 field만 읽고 나머지를 소비하지 않으면 뒤쪽 malformed JSON을 발견하지 않을 수 있다. 이는 partial extraction에 유리한 특성이지만, 입력 전체 무결성을 요구하는 경로에서는 위험하다.

오류 정책을 두 모드로 나눈다.

- **부분 추출 모드**: 필요한 field가 유효하면 처리하고, 읽지 않은 tail의 완전한 검증은 요구하지 않는다. telemetry나 best-effort log에 적합할 수 있다.
- **전체 검증 모드**: schema에 필요한 모든 field와 document 끝을 소비하고 trailing garbage, UTF-8, type·range 오류를 거부한다. 결제·권한·영속 저장 입력에 필요하다.

exception 사용 여부와 `simdjson_result` error handling도 코드베이스 전체에서 통일한다. `NO_SUCH_FIELD`, `INCORRECT_TYPE`, `NUMBER_OUT_OF_RANGE`, `CAPACITY`, malformed JSON을 같은 400 오류로 뭉개면 관측성과 보안 대응이 약해진다. 외부에는 제한된 오류를 주더라도 내부 metric에는 parser error code, document size, endpoint와 sanitized fixture ID를 남긴다.

## parser 재사용은 빠르지만 메모리 상한이 된다

공식 성능 문서는 parser를 한 번 만들고 반복 재사용하면 내부 buffer 할당을 유지해 cache와 allocation 비용을 줄일 수 있다고 권장한다. 동시에 장기 실행 서버에서는 한 번 들어온 거대한 문서 때문에 parser capacity가 커진 채 유지될 수 있다. 드문 500MB 요청 하나가 worker마다 큰 메모리를 붙잡게 만들 수 있다는 뜻이다.

![simdjson parser 재사용의 처리량 이점과 capacity·동시성 위험을 함께 관리하는 서버 구조](https://heracles-jo.github.io/assets/img/posts/simdjson-on-demand-parsing-validation/parser-pool.svg)
_그림 2. parser pool은 allocation을 줄이지만 요청 크기 등급, 최대 capacity와 동시 사용 금지가 함께 있어야 한다._

문서의 `max_capacity`와 고정 allocation 기능을 사용해 endpoint별 상한을 둔다. 작은 일반 요청과 큰 batch를 같은 parser pool로 처리하지 말고 size class를 분리한다. `CAPACITY`는 서버 오류가 아니라 정책상 payload too large로 매핑할 수 있다. pool 크기는 CPU thread 수만 보고 잡지 말고 parser당 유지 memory와 peak 동시 요청을 곱해 정한다.

메모리 재사용 성능은 allocation count, retained capacity, RSS high-water mark, 큰 요청 이후 정상 크기 요청의 latency로 측정한다. 단순 microbenchmark가 parser 하나를 영원히 재사용하는 결과만 보여 주면 multi-tenant server의 메모리 압력을 놓친다.

## 실제 JSON 분포가 benchmark를 결정한다

공식 프로젝트 benchmark는 라이브러리의 잠재력을 보여 주지만 서비스의 승자를 정하지 않는다. production JSON은 작은 API request, 중간 event, 큰 batch, NDJSON, escaped Unicode, 숫자 중심 payload, 깊은 nesting이 섞인다. 필요한 field가 문서 앞쪽에 있는지 뒤쪽에 있는지도 On-Demand 이득을 바꾼다.

[SWC Rust 웹 도구체인 글](/posts/github-trending-swc-rust-web-toolchain/)에서 합성 compile 속도보다 실제 플러그인·source map 경로가 중요했던 것처럼, simdjson도 corpus를 층화해야 한다. [ScriptC 네이티브 TypeScript 컴파일러](/posts/scriptc-typescript-native-compiler/)와 비교할 때도 “Rust/C++라 빠르다”가 아니라 경계 변환과 오류 의미를 포함한 end-to-end 비용을 본다.

| 분포 축 | 반드시 나눌 구간 |
|---|---|
| 크기 | p50, p95, p99, 최대 허용치 |
| 구조 | flat, nested, large array, sparse field |
| 문자열 | ASCII, escaped, 다국어 UTF-8, 긴 string |
| 숫자 | integer, decimal, exponent, 경계·overflow |
| 유효성 | 정상, truncation, trailing garbage, 잘못된 UTF-8 |
| 접근 | 전체 field, 10% field, 앞쪽·뒤쪽 field |

비교 대상은 현재 parser, simdjson DOM, On-Demand 세 경로가 좋다. wall time과 GB/s 외에 p99, allocations, peak·retained RSS, error 분류 정확도, 복사된 byte, 코드 복잡도를 기록한다. [Univer 임베디드 스프레드시트 엔진](/posts/univer-embedded-spreadsheet-engine/)처럼 큰 JSON 상태를 다루는 애플리케이션이라면 parse 속도만이 아니라 변경·직렬화·UI thread 점유까지 포함해야 한다.

교체 승인은 microbenchmark 뒤의 shadow 검증으로 마무리한다. production payload를 개인정보 제거 후 재생하거나, 제한된 트래픽에서 기존 parser와 On-Demand 결과를 동시에 계산해 정규화된 구조체 hash와 오류 code를 비교한다. 숫자는 문자열 직렬화가 아니라 범위와 값으로, object는 field 순서와 무관한 canonical form으로 비교해야 parser 표현 차이를 회귀로 오인하지 않는다. mismatch에는 payload 전체 대신 fixture ID, 최초로 다른 JSON path, 두 경로의 error category를 남긴다.

canary에서는 endpoint별 fallback 횟수도 품질 지표다. On-Demand 오류 뒤 같은 buffer를 기존 parser로 다시 읽을 수 있는지 소유권을 명시하고, fallback 때문에 p99와 메모리가 두 배가 되는 경로를 부하 시험한다. mismatch가 0이어도 padding 복사와 장기 보관 string 복사가 처리량 이득을 상쇄하면 이식 범위를 일부 endpoint로 제한하는 편이 맞다.

simdjson On-Demand는 필요한 값만 순방향으로 소비할 수 있는 경로에서 강력하다. 그러나 padding과 lifetime을 숨긴 wrapper, DOM 습관을 유지한 임의 접근, 오류를 확인하지 않는 partial parse는 속도를 얻는 대신 불안정성을 만든다.

최종 승인 조건은 세 가지다. **입력 capacity와 모든 view의 수명이 코드에서 증명되는가. field 접근 순서와 오류 소비 정책이 On-Demand 모델에 맞는가. 실제 크기·구조·오류 분포에서 p99와 retained memory까지 개선되는가.** 이 조건을 만족할 때 simdjson은 benchmark용 고속 parser가 아니라 예측 가능한 production 구성 요소가 된다.

## 1차 자료와 확인 범위

- [simdjson 공식 저장소와 README](https://github.com/simdjson/simdjson)
- [공식 Basics 문서](https://simdjson.github.io/simdjson/md_doc_2basics.html)
- [On-Demand 설계](https://simdjson.github.io/simdjson/md_doc_2ondemand__design.html)
- [Performance와 parser 재사용·padding](https://simdjson.github.io/simdjson/md_doc_2performance.html)
- [공식 API 문서](https://simdjson.github.io/simdjson/)
- [`v5.4.1` release](https://github.com/simdjson/simdjson/releases/tag/v5.4.1)

저장소 수치와 릴리스는 2026년 12월 19일 KST 공개 GitHub API·공식 문서 확인 시점의 스냅샷이다. 실제 이식에서는 사용하는 tag의 헤더와 해당 버전 문서를 기준으로 lifetime·오류 계약을 다시 확인해야 한다.
