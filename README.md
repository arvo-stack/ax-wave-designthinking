# ax-wave-designthinking

데이터 기반 디자인 씽킹으로 서비스 아이디어를 기획하는 작업 공간입니다.
리서치 → 문제 정의 → 아이디어 → 프로토타입 → 고객 인터뷰까지 디자인 씽킹 5단계의 산출물을 이 저장소에 모읍니다.

- 기준 문서: [`worksheet.md`](worksheet.md) (원본: [wild-mental/ax-wave-design-thinking-wildmental](https://github.com/wild-mental/ax-wave-design-thinking-wildmental))
- 온라인 자료실: https://wild-mental.github.io/ax-wave-design-thinking-wildmental/

## 기본 정보

| 칸 | 작성 |
|---|---|
| 내가 고른 고객군 | 세대·젠더·정치 등 가치관이 다른 동료와 함께 일하는 조직 구성원 (지불자: 기업 HR) |
| 내가 풀 문제 | 가치관이 다른 동료와 의견이 부딪힐 때 대화하는 방법을 몰라 침묵하거나 피하게 되고, 협업과 관계가 무너진다 |
| 출발한 문제 | 정서적 양극화 (검토했던 후보: 디지털 격차 · 정서적 양극화 · 사회적 고립) |

## 폴더 구조

```
.
├── README.md
├── worksheet.md                 # 모든 산출물의 요약과 완료 기준 체크리스트
├── research/                    # 1~4단계 리서치·분석 전문
│   ├── status-report.md         # 현황 분석 노트
│   ├── stakeholders.md          # 이해관계자 목록 (수혜자 / 지불자)
│   ├── market-tam-sam.md        # TAM·SAM 시장 분석
│   ├── market-sources/          # 시장 리서치 원자료 (A 기존 솔루션 · B 기업 지출 · C 지불 의사 · D 정부 지원)
│   ├── causes-hypotheses.md     # 핵심 원인과 검증 가설
│   ├── segment-map.md           # 세그먼트 맵
│   ├── solution-som.md          # 솔루션 정의와 SOM
│   ├── service-concept.md       # 서비스 기획서 (말문 · 사용자·루프·화면)
│   ├── problem-importance-*.md  # 문제별 임팩트 비즈니스 중요성 평가
│   ├── opportunity-*.md         # 문제별 기회·공백 영역
│   ├── problem-tree-*.md        # 문제별 문제나무 (뿌리·줄기·가지와 순환 고리)
│   ├── service-focus-*.md       # 서비스로 풀 수 있는 영역 평가와 포커스
│   └── competitors-hr-tools.md  # 가치관 갈등 대화 관련 기존 HR 도구 사례
├── prototype/
│   ├── demo-page-plan.md        # 서비스 소개 + 데모 페이지 제작 계획서 (섹션·대상별 설득·워크플로우)
│   └── concept-prototype.html   # 인터뷰에서 보여 줄 1~3화면 개념 프로토타입
└── interviews/                  # 5단계 고객 인터뷰
    ├── persona-cards.md         # 인터뷰 대상 페르소나 카드
    ├── interview-plan.md        # JTBD 인터뷰 계획서 (PARTS+C)
    ├── pair-interview-notes.md  # 짝 롤플레잉 인터뷰 기록
    ├── virtual-interviews.md    # AI 가상 인터뷰 기록
    └── interview-report.md      # 인터뷰 결과 보고서 · JTBD 요약 카드 · 4 Forces
```

## 디자인 씽킹 5단계와 산출물

| 단계 | 하는 일 | 산출물 |
|---|---|---|
| 1. 공감 | 간접 리서치로 문제의 범위·강도와 이해관계자 파악 | `research/status-report.md` · `research/stakeholders.md` · 개정 메모 |
| 2. 정의 | 고객군을 좁히고 핵심 원인과 문제를 한 장에 고정 | 고객군·임팩트 메모 · 문제나무 · 문제정의서 (`worksheet.md`) |
| 3. 아이디어 | 시장을 좁히고 틀릴 수 있는 가설과 세그먼트 도출 | `research/market-tam-sam.md` · `research/causes-hypotheses.md` · `research/segment-map.md` |
| 4. 프로토타입 | 가설과 이어진 솔루션을 정의하고 화면으로 보여 주기 | `research/solution-som.md` · `prototype/concept-prototype.html` |
| 5. 테스트 | JTBD 인터뷰로 가설을 검증하고 문제정의 개정 | `interviews/` 전체 |

## 일정

| 날짜 | 목표 | 산출물 |
|---|---|---|
| Day 1 · 11/30 (월) | 문제를 발굴하고 가설 수립 | `worksheet.md` · `research/` 앞 4개 파일 |
| Day 2 · 12/1 (화) | 가설을 보여 주고 검증 | `research/` 뒤 2개 파일 · `prototype/` · `interviews/` · `worksheet.md` |

## 작업 규칙

1. 지시문 결과 **전문**은 각 폴더 파일에, **요약**은 `worksheet.md`의 해당 칸에 적습니다.
2. `worksheet.md` 표 칸 안에서는 `|` 기호와 줄 바꿈을 쓰지 않습니다. 여러 항목은 `1) 2)`나 ` · `로 나눕니다.
3. 산출물마다 완료 기준 체크리스트를 `- [x]`로 모두 채우면 완료입니다.
4. 짝 롤플레잉(사람)과 AI 가상 인터뷰 결과는 섞지 않고 따로 기록합니다.
5. 하루를 마칠 때 커밋하고 푸시합니다.
