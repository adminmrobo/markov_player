# 플레이어의 다음 수 — 마르코프 모델로 읽는 게임 행동

![박사, 조수, 초파리 연구원, 주판봇이 모니터의 행동 기록 줄을 바라보는 연구실 장면](assets/og_mk.jpg)

> 다음 행동을 맞히려면, 과거를 얼마나 기억해야 할까?

게임 플레이어의 다음 행동을 마르코프 모델로 예측하는 **AI 연구실 해설 대시보드**입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 모든 실험을 브라우저에서 직접 돌려 볼 수 있습니다.

- **바로 보기:** https://adminmrobo.github.io/markov_player/
- **대시보드:** [https://adminmrobo.github.io/markov_player/markov_player.html](https://adminmrobo.github.io/markov_player/markov_player.html)

## 구성

| 단계 | 내용 | 직접 해 보는 것 |
|---|---|---|
| 격투 무대 | 조수(하루)가 공격·방어·회피·스킬로 움직이고, 박사가 모델 예측대로 막는다 | 0차·1차·2차 모델로 막은 비율 비교 |
| ① 빈도 모델 | 가장 자주 하는 행동만 고르는 0차 기준선 | 행동 빈도 막대, 행동으로 보기 |
| ② 1차 마르코프 | 지금 행동으로 다음을 정하는 4×4 전이 표, 무기억성 | 전이 표 히트맵 |
| 행렬 | 전이 표를 여러 번 곱하기: π₀ × Pⁿ, 장기 분포, 흡수 상태 | 곱하는 횟수 슬라이더, 신규·활동·휴면·이탈 100명의 흐름 |
| ③ 2차 마르코프 | (직전, 지금) 한 쌍을 상태로 묶으면 다시 무기억 | 같은 '공격'이라도 직전에 따라 달라지는 확률 |
| ④ 고차와 빈자리 | 3차 표 256자리와 데이터 부족 | 학습 기록 60~5,000개 슬라이더 |
| 대결 | 초파리 연구원(2차) 대 주판봇(3차), 기록 150개 | 먼저 맞혀 보고 결과 보기 |
| ⑤ 조건부확률·베이즈 | 네 개념 비교, 조건 뒤집기, 플레이 스타일 추정, 사전 믿음으로 빈자리 메우기 | 실험 3개 |
| ⑥ 칼만 필터 비교 | 마르코프 체인 · HMM · 칼만 필터를 "상태가 보이나 / 상태 값" 두 기준으로 정리 | 흔들리는 위치로 상대 캐릭터 위치 추정 |
| 현장 점검 | 실제 게임 로그에 쓸 때 9가지 점검, 실제 연구 두 편 | — |
| 지식 색인·꾸러미 | 개념 92개 · 관계 120개, 검색과 미니 그래프 | JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP 내려받기 |

확인 퀴즈 14문항과 용어 말풍선이 있습니다.

## 파일

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html`은 외부 파일 없이 열립니다(글꼴만 Google Fonts에서 받음). 내려받아 더블클릭해도 됩니다.

## 데이터와 정확성

- 플레이 기록(학습 60~5,000개, 시험 4,000개)은 시드를 고정해 만든 **장난감 데이터**입니다. 실제 게임 로그가 아닙니다.
- 신규·활동·휴면·이탈 표와 칼만 필터 실험의 위치·잡음도 설명을 위해 정한 값입니다.
- 화면의 적중률, 대결 결과, 인원, 오차는 모두 이 값들에서 계산한 결과입니다.
- "실제 연구에서는"의 두 연구는 숨은 마르코프 모델(HMM)을 썼고, 이 페이지의 실험과 데이터·모델이 다릅니다.

## 출처

1. Markov, A. A. (1906). 서로 기대는 값들에 대수의 법칙을 확장한 첫 논문. (원제·게재지 확인 필요)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## 인용

> 안상선 (2026). 플레이어의 다음 수 — 마르코프 모델로 읽는 게임 행동. AI 연구실 해설 대시보드, v1.4.

## 캐릭터와 저작권

박사 · 조수(하루) · 초파리 연구원 · 주판봇(외국어판 AbaBot)의 이름·설정·그림은 저작권자 **안상선(개인)** 에게 있으며 허락 없이 쓸 수 없습니다. 캐릭터 그림은 [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) 캐릭터 팩 1.3(@5269662)을, 격투 무대의 동작은 같은 저장소의 [동작·의상 라이브러리](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) fight 1.4(하루 A3·A6·A11, 박사 D3·D7·D11)를 씁니다.

---

글 · 안상선 ((주)M-Robo 대표) · v1.4 · 2026-12-19
