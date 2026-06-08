# 프로젝트 1. 자동화 도구 비교 구현

## 1. 워크플로우 개요

구현 주제는 **Google Form 문의 접수 자동 분류**이다.

사용자가 Google Form으로 문의를 제출하면 자동화 도구가 응답 데이터를 읽고, `긴급도` 에 따라 `긴급 접수`와 `일반 접수`로 분기한다. 긴급 문의는 Google Sheets에 기록한 뒤 Gmail로 알림 메일을 보내고, 일반 문의는 Google Sheets에 기록한다.

## 2. 사용 도구

- Make
- Zapier

두 도구 모두 동일한 흐름으로 구현했다.

```text
Trigger: Google Forms 새 응답 감지
  └─ Router / Paths: 긴급도 기준 분기
      ├─ 긴급 접수: Google Sheets 행 추가 + Gmail 알림 발송
      └─ 일반 접수: Google Sheets 행 추가
```

## 3. Trigger, Action, 조건 분기

| 구분 | 이번 구현에서의 역할 |
|---|---|
| Trigger | Google Form에 새 응답이 제출되면 워크플로우를 시작한다. |
| Action 1 | 문의 데이터를 Google Sheets의 접수 목록에 행으로 추가한다. |
| Action 2 | 긴급 문의인 경우 Gmail로 알림 메일을 발송한다. |
| 조건 분기 | `긴급도 = 높음`이면 긴급 접수 경로로, `긴급도 = 보통`이면 일반 접수 경로로 보낸다. |

## 4. Make 구현

### 구성

- Trigger: Google Forms - Watch Responses
- Router: 긴급 접수 / 일반 접수 분기
- 긴급 접수 Action 1: Google Sheets - Add a Row
- 긴급 접수 Action 2: Gmail - Send an email
- 일반 접수 Action: Google Sheets - Add a Row

### 워크플로우 구성 화면

![Make workflow](./screenshots/make-workflow.png)

## 5. Zapier 구현

### 구성

- Trigger: Google Forms - New Form Response
- Paths: Path A / Path B 분기
- Path A Action 1: Google Sheets - Create Spreadsheet Row
- Path A Action 2: Gmail - Send Email
- Path B Action: Google Sheets - Create Spreadsheet Row

### 워크플로우 구성 화면

![Zapier workflow](./screenshots/zapier-workflow.png)

## 6. 실행 결과

### Google Form 응답 데이터

이름과 이메일은 개인정보 보호를 위해 마스킹했다.

![Source form responses](./screenshots/source-form-responses-masked.png)

### 긴급 접수 시트 결과

`긴급도 = 높음`인 데이터가 긴급 접수 경로로 이동했다. Make와 Zapier 실행 결과가 모두 기록된 것을 확인할 수 있다.

![Urgent sheet result](./screenshots/urgent-sheet-result-masked.png)

### 일반 접수 시트 결과

`긴급도 = 보통`인 데이터가 일반 접수 경로로 이동했다. Make와 Zapier 실행 결과가 모두 기록된 것을 확인할 수 있다.

![Normal sheet result](./screenshots/normal-sheet-result-masked.png)

### Gmail 알림 결과

긴급 문의 경로에서 Gmail 알림이 발송되었다. 메일 제목과 본문 미리보기는 개인정보 보호를 위해 마스킹했다.

![Gmail result](./screenshots/gmail-result-masked.png)

## 7. 비교 분석

| 비교 항목 | Make | Zapier |
|---|---|---|
| UI/UX | 캔버스에 모듈을 배치하는 시각적 노드 방식이라 전체 흐름과 분기 구조를 한눈에 보기 쉽다. | 단계가 위에서 아래로 이어지는 리스트 방식이라 처음 설정하기 쉽고 각 단계의 입력값을 순서대로 확인하기 좋다. |
| 조건 분기 설계 | Router와 필터 조건을 조합해 여러 경로를 시각적으로 표현하기 좋다. | Paths 기능으로 분기할 수 있으며, 각 Path 안에서 조건과 액션을 순서대로 구성한다. |
| 설정 난이도 | 모듈, 번들, 필터 개념을 익혀야 해서 초반 학습 곡선이 있다. | Trigger와 Action을 순서대로 고르는 구조라 초보자가 접근하기 쉽다. |
| 데이터 매핑 | 이전 모듈의 출력값을 다음 모듈에 세밀하게 매핑하기 좋다. | 폼 필드와 액션 필드가 친절하게 표시되어 단순 매핑이 쉽다. |
| 무료 플랜 범위 | 공식 가격 페이지 기준 Free 플랜은 월 1,000 credits, Router & filters, 15분 최소 실행 간격을 제공한다. | 공식 도움말 기준 Free 플랜은 월 100 tasks, 15분 polling interval, 기본적으로 2-step Zap workflows를 제공한다. |
| 실행 로그 확인 | 각 실행 이력에서 모듈별 입력/출력 데이터를 시각적으로 따라가기 좋다. | Task History에서 실행 성공 여부와 단계별 결과를 확인할 수 있다. |
| 확장성 | 복잡한 분기, 데이터 가공, 여러 서비스 조합에 강하다. | 넓은 앱 생태계와 쉬운 설정이 장점이며 빠른 업무 자동화에 적합하다. |
| 이번 과제 적합성 | Router 구조가 화면에 명확히 보여 보고서용 흐름 설명에 유리했다. | 같은 흐름을 빠르게 재현하기 좋았고, Paths로 조건 분기 요구사항을 충족할 수 있었다. |

## 8. 장단점 정리

### Make

장점:

- 전체 워크플로우가 캔버스에 보여 분기 구조를 설명하기 쉽다.
- Router와 필터를 사용하면 긴급/일반처럼 여러 조건 경로를 직관적으로 구성할 수 있다.
- Google Sheets, Gmail 등 기본 업무 도구 연동이 충분하다.

단점:

- 처음에는 모듈 출력값, 번들, 필터 설정 방식이 낯설 수 있다.
- 화면이 자유 배치 방식이라 단계가 많아지면 정리 습관이 필요하다.

적합한 상황:

- 조건 분기가 많거나, 여러 앱을 병렬로 연결하는 자동화
- 실행 흐름을 시각적으로 설명해야 하는 과제나 팀 공유용 워크플로우

### Zapier

장점:

- Trigger와 Action을 순서대로 추가하는 방식이라 설정 흐름이 단순하다.
- 연결 가능한 앱 범위가 넓어 일반적인 SaaS 자동화에 빠르게 적용할 수 있다.
- 각 단계 테스트가 명확해서 처음 자동화를 만드는 사람에게 적합하다.

단점:

- 복잡한 분기 구조는 Make보다 전체 그림을 한눈에 보기 어렵다.
- 무료 플랜은 멀티스텝 자동화와 월 task 한도 측면에서 제약을 빨리 느낄 수 있다.

적합한 상황:

- 빠르게 단순 자동화를 만들고 검증해야 하는 경우
- 비개발자가 폼 제출, 시트 기록, 알림 발송 같은 표준 업무 자동화를 구성하는 경우

## 9. 결론

이번 워크플로우처럼 `폼 제출 → 조건 분기 → 시트 기록 → 긴급 알림` 구조는 Make와 Zapier 모두로 구현 가능했다. 다만 과제처럼 조건 분기 구조를 설명하고 화면 캡처로 증명해야 하는 경우에는 Make의 시각적 Router 구조가 더 이해하기 쉬웠다.

반면 Zapier는 단계별 설정이 직관적이어서 같은 자동화를 빠르게 재현하는 데 유리했다. 따라서 복잡한 분기와 시각적 설명이 중요하면 Make, 단순 업무를 빠르게 자동화하고 다양한 앱과 연결하는 것이 중요하면 Zapier가 더 적합하다고 판단했다.

## 10. 참고 자료

- [Make Pricing](https://www.make.com/en/pricing)
- [Zapier Free plan help](https://help.zapier.com/hc/en-us/articles/32337438839565-What-s-included-in-Zapier-s-Free-plan)
- [Zapier Pricing overview](https://zapier.com/pricing)
