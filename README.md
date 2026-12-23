# Branch & Prune

**가지를 뻗어 보고(Branch), 아닌 가지는 쳐내는(Prune) 사이드 프로젝트 실험실입니다.**

생활과 일에서 겪은 불편을 작은 서비스로 만들어 직접 써 봅니다. 저는 비개발자이고, 코드는 AI와 함께 만듭니다. 완성된 화면뿐 아니라 어떤 선택지를 놓고 고민했고 무엇을 왜 버렸는지까지 남깁니다.

## 만들어 본 서비스

### 1. 리쿠르터닝포인트: 직무명 대신 해 본 경험으로 채용공고 찾기

**[데모 바로 눌러 보기](https://turningpoint-demo.vercel.app)**

| 첫 화면 | 경험 고르기 | 결과 |
|---|---|---|
| <img src="showcase/social/recruiturning-point/screenshots/01-home.png" width="220" alt="리쿠르터닝포인트 첫 화면"> | <img src="showcase/social/recruiturning-point/screenshots/02-keywords.png" width="220" alt="경험 키워드를 고르는 화면"> | <img src="showcase/social/recruiturning-point/screenshots/03-result.png" width="220" alt="매칭율과 이유를 보여주는 결과 화면"> |

- **문제:** 같은 영업직이라도 하는 일이 다른데, 공고를 하나씩 열어 봐야 알 수 있었습니다.
- **해결 방식:** 필터를 늘리는 대신, 해 본 일을 고르면 80% 이상 맞는 공고만 이유와 함께 보여주도록 했습니다. 고르기 전에 앞의 답과 어울리는 선택지를 먼저 추천합니다.
- **가장 큰 고민:** 채용 플랫폼은 사람과 공고가 많이 모여야 하지만, 마케팅보다 처음 온 사람이 떠나지 않게 하는 것을 먼저 하기로 했습니다. 로그인 없이 써 보고, 타이핑 대신 고르고, 무료로도 계속 쓸 수 있게 했습니다.
- **버린 것:** 다닌 회사와 이력을 적는 칸을 없앴습니다. 직무를 바꾸는 사람도 경험만으로 보이기를 바랐습니다. ([이유와 한계](decisions/DR-005-experience-only-no-work-history.md))
- **직접 해본 결과:** 결과까지 5분 30초가 걸려 질문을 나눴고, 다시 해보니 2분 30초가 걸렸습니다. (저 1명 기준, 4차 데모)
- **더 보기:** [소개](showcase/social/recruiturning-point/README.md) · [사업 계획](showcase/social/recruiturning-point/business-plan.md) · [서비스 정책](showcase/social/recruiturning-point/service-policy.md) · [데이터 구축 현황](showcase/social/recruiturning-point/data-status.md)

### 2. 상비약 안전 확인: 집에 있는 약, 지금 써도 되는지 확인하기

- **문제:** 상자에 적힌 기한은 뜯지 않았을 때의 기준이라, 이미 뜯은 약은 써도 되는지 알기 어렵습니다.
- **해결 방식:** 기한과 개봉일을 함께 확인하고, 약사에게 보여줄 한 장 요약을 만들도록 했습니다.
- **버린 것:** 처음 생각은 "약 추천 AI"였습니다. 진단이나 복약지도가 될 위험이 커서 안전 확인과 상담 준비로 범위를 줄였습니다.
- **더 보기:** [소개](showcase/daily/home-med-safety-check/README.md) · [범위를 줄인 이유](decisions/DR-001-home-med-safety-scope.md)

두 서비스 모두 가상 데이터로 만든 데모이며, 실제로 운영하는 서비스가 아닙니다.

## 문제를 이렇게 풀어 갑니다

```mermaid
flowchart LR
  A[직접 겪은 불편] --> B[선택지 비교]
  B --> C[작은 데모]
  C --> D[직접 테스트]
  D --> E{남길까?}
  E -->|남김| F[정책·데이터·사업 정리]
  E -->|버림| G[이유와 재검토 조건 기록]
  F --> C
```

| 궁금한 점 | 볼 수 있는 곳 |
|---|---|
| 왜 이 방법을 골랐는지 | [DR-002: 필터 대신 매칭율을 고른 과정](decisions/DR-002-recruiturning-point-matching.md) |
| 무엇을 감수하고 버렸는지 | [DR-005: 이력 칸을 없애고 경험만 받은 이유](decisions/DR-005-experience-only-no-work-history.md) |
| 막혔을 때 어떻게 고쳤는지 | [리쿠르터닝포인트 문제 기록 30건](showcase/social/recruiturning-point/problem-log.md) |
| 예외 상황을 어떻게 정리하는지 | [서비스 정책서 초안](showcase/social/recruiturning-point/service-policy.md) |
| 어떻게 돈을 벌 수 있다고 보는지 | [무료와 유료를 나누고 손익을 계산해 본 사업 계획](showcase/social/recruiturning-point/business-plan.md) |

## AI와는 이렇게 나눠 일합니다

문제를 정하고, 범위와 정책 방향을 고르고, 공개할지 버릴지 결정하는 일은 제가 합니다.

| AI에게 맡긴 일 | 제가 판단한 일 | 결과를 확인한 방법 |
|---|---|---|
| 코드 작성 | 어떤 화면과 순서가 필요한지 | 직접 써 보며 시간을 재고 불편한 점을 기록 |
| 가상 데이터 만들기 | 직무 10개, 10건씩, 요구 경험은 모두 다르게 | 겹침과 누락을 프로그램으로 점검 |
| 자료 조사와 문서 정리 | 무엇을 채택하고 버릴지 | 출처를 적고, 확인하지 못한 것은 "확인 필요"로 표시 |

직접 해본 것과 자동으로 확인한 것을 나눠 적고, 직접 잰 값과 가설도 구분합니다. AI에게 주는 작업 규칙은 [`CLAUDE.md`](CLAUDE.md)에 있습니다.

## 공개하기 전에 확인하는 4가지

1. 직접 해본 날짜와 결과가 있는가
2. 실패하거나 고친 기록이 있는가
3. 처음 보는 사람이 3분 안에 이해할 수 있는가
4. 회사 기밀, 개인정보, 과장된 숫자가 없는가

건강과 채용처럼 법을 확인해야 하는 주제는 문서 아래에 "확인 필요"로 표시합니다. 만들 때 쓰는 양식은 [`_templates`](_templates)에 있습니다.

---
제휴, 운영, 서비스 기획 같은 구조화 사업개발과 AI 전환(AX) 도입 업무로 이어 가고 싶어 만든 기록입니다.
