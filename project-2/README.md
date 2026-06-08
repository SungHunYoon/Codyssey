# 프로젝트 2. 자유 주제 자동화 설계 및 구현

## 1. 자동화 주제

구현 주제는 **채용 메일 자동 분류 및 기록**이다.

채용 관련 메일은 면접 안내, 코딩테스트 안내, 전형 결과, 기타 안내 메일이 섞여 들어온다. 기존에는 Gmail을 직접 열어 메일 제목과 본문을 확인한 뒤 어떤 유형의 메일인지 판단하고, 필요한 내용을 스프레드시트에 따로 기록해야 했다.

이번 자동화는 Gmail에 새 메일이 도착하면 AI가 메일 제목과 내용을 읽고 카테고리를 분류한 뒤, 분류 결과에 따라 Google Sheets의 해당 기록 경로로 자동 저장되도록 구성했다.

## 2. 선정 도구 및 이유

선정 도구는 **Make**이다.

Make를 선택한 이유는 다음과 같다.

- Gmail, Make AI Toolkit, Router, Google Sheets를 하나의 시각적 흐름으로 연결할 수 있다.
- Router를 사용하면 AI가 반환한 카테고리 값을 기준으로 여러 분기 경로를 명확하게 나눌 수 있다.
- 각 분기마다 다른 Google Sheets 기록 액션을 연결할 수 있어 `면접`, `코딩테스트`, `전형결과`, `기타`처럼 카테고리별 기록 구조를 만들기 쉽다.
- 실행 화면에서 Trigger, AI Action, Filter/Router, Sheet 기록 단계를 한눈에 확인할 수 있어 과제 보고서에 적합하다.

## 3. 워크플로우 설계

```text
Trigger: Gmail - Watch emails
  └─ AI Action: Make AI Toolkit - Categorize text
      └─ Router: AI 분류값 기준 조건 분기
          ├─ 면접: Google Sheets - Add a Row
          ├─ 코딩테스트: Google Sheets - Add a Row
          ├─ 전형결과: Google Sheets - Add a Row
          └─ 기타: Google Sheets - Add a Row
```

## 4. 단계별 동작 설명

| 단계 | 구성 요소 | 역할 |
|---|---|---|
| 1 | Gmail - Watch emails | 새 채용 메일이 수신되면 자동화가 실행된다. |
| 2 | Make AI Toolkit - Categorize text | 메일 제목과 본문을 읽고 `면접`, `코딩테스트`, `전형결과`, `기타` 중 하나로 분류한다. |
| 3 | Router | AI가 반환한 카테고리 값을 기준으로 필터 조건을 적용한다. |
| 4 | Google Sheets - Add a Row | 분류된 카테고리, 분류 이유, 메일 정보 등을 스프레드시트에 기록한다. |

## 5. 조건 분기 기준

| 분기 | 조건 | 기록 목적 |
|---|---|---|
| 면접 | AI 분류값이 `면접`인 경우 | 면접 일정, 면접 안내 메일을 따로 기록한다. |
| 코딩테스트 | AI 분류값이 `코딩테스트`인 경우 | 코딩테스트 안내, 과제 테스트 관련 메일을 기록한다. |
| 전형결과 | AI 분류값이 `전형결과`인 경우 | 합격, 불합격, 다음 전형 안내 등 결과성 메일을 기록한다. |
| 기타 | 위 세 조건에 해당하지 않는 경우 | 일반 채용 안내, 온보딩, 공지성 메일 등을 기록한다. |

## 6. 구현 화면 캡처

아래 화면에서 Gmail 수신 메일을 Trigger로 사용하고, Make AI Toolkit으로 텍스트를 분류한 뒤 Router를 통해 4개 경로로 분기하는 구조를 확인할 수 있다.

![Make AI email workflow](./screenshots/make-ai-email-workflow.png)

## 7. 실행 결과 화면 캡처

아래 화면은 자동화 실행 후 Google Sheets에 기록된 결과이다. 보낸사람과 제목은 개인정보 보호를 위해 마스킹했다.

![Sheet result](./screenshots/sheet-result-masked.png)
