**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 플레이어의 다음 수 — 마르코프 모델로 읽는 게임 행동

![박사, 조수, 초파리 연구원, 주판봇이 모니터의 행동 기록 줄을 바라보는 연구실 장면](assets/og_mk.jpg)

> 다음 행동을 맞히려면, 과거를 얼마나 기억해야 할까?

게임 플레이어의 다음 행동을 마르코프 모델로 예측하는 **AI 연구실 해설 대시보드**입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 모든 실험을 브라우저에서 직접 돌려 볼 수 있습니다.

- **바로 보기:** https://adminmrobo.github.io/markov_player/
- **대시보드:** [https://adminmrobo.github.io/markov_player/markov_player.html](https://adminmrobo.github.io/markov_player/markov_player.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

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

---

<a id="en"></a>

# A player's next move — reading game behavior with a Markov model

![Doctor, Assistant, Fruit Fly Researcher, and AbaBot looking at a behavior-log line on a monitor in the lab](assets/og_mk.jpg)

> How much past must we remember to predict the next move?

This is the **AI Lab Explainer Dashboard** that predicts a game player's next move with Markov models. The Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot guide you, and you can run every experiment yourself in the browser.

- **Open directly:** https://adminmrobo.github.io/markov_player/index.en.html
- **Dashboard:** [https://adminmrobo.github.io/markov_player/markov_player.en.html](https://adminmrobo.github.io/markov_player/markov_player.en.html)

## Language

This series is available in Korean (original) and six translations.

- How to choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: on first visiting the Korean page, if the browser language is supported, it moves to that language's page. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translation files are named `name.lang-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## Structure

| Stage | Content | What you do |
|---|---|---|
| Fighting arena | The Assistant (Haru) moves with attack, defense, dodge, and skill, and the Doctor blocks as the model predicts | Compare block rates of the 0th, 1st, and 2nd-order models |
| ① Frequency model | A 0th-order baseline that always picks the most frequent action | Action frequency bars, actions as stories |
| ② First-order Markov | A 4×4 transition table that picks the next move from the current move; memorylessness | Transition table heatmap |
| Matrix | Multiplying the transition table repeatedly: π₀ × Pⁿ, long-run distribution, absorbing state | Multiply-count slider, flow of 100 new/active/dormant/churned users |
| ③ Second-order Markov | Grouping (previous, current) as the state restores memorylessness | The same 'attack' gives different probabilities depending on the previous move |
| ④ Higher orders and empty cells | The 3rd-order table's 256 cells and data shortage | Training record slider, 60–5,000 records |
| Showdown | Fruit Fly Researcher (2nd-order) vs AbaBot (3rd-order), 150 records | Guess first, then show result |
| ⑤ Conditional probability and Bayes | Comparing four concepts, flipping conditions, inferring play style, filling empty cells with a prior | 3 experiments |
| ⑥ Kalman filter comparison | Organizes Markov chain, HMM, and Kalman filter by two criteria: "is the state visible" and "state value" | Estimating an opponent's position from noisy positions |
| Field checklist | 9 checks for using real game logs, two real research papers | — |
| Knowledge index and bundle | 92 concepts · 120 relations, search and a mini graph | Download JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP |

Includes 14 check questions and term tooltips.

## Files

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html` opens without external files (only the font loads from Google Fonts). You can also download it and double-click.

## Data and accuracy

- Player records (training 60–5,000, test 4,000) are **toy data** generated with a fixed seed. They are not real game logs.
- The new/active/dormant/churned table and the position and noise in the Kalman experiment are also values chosen for illustration.
- The accuracies, showdown results, user counts, and errors on screen are all computed from these values.
- The two studies in "In real research" used hidden Markov models (HMM), and their data and models differ from the experiments on this page.

## Sources

1. Markov, A. A. (1906). The first paper extending the law of large numbers to mutually dependent values. (Original title and publication venue: needs checking)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## Citation

> Ahn Sangsun (2026). The Player's Next Move: Reading Game Behavior with Markov Models. AI Lab Explainer Dashboard, v1.4.

## Characters and Copyright

The names, settings, and artwork of the Doctor, the Assistant (Haru), the Fruit Fly Researcher, and AbaBot (the English-edition name is AbaBot) belong to the copyright holder, **Ahn Sangsun (individual)**, and may not be used without permission. Character art comes from [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions), Character Pack 1.3 (@5269662). Fight-stage motions come from the [Motion and Costume Library](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) fight 1.4 in the same repository (Haru A3, A6, A11; Doctor D3, D7, D11).

---

Written by Ahn Sangsun (CEO, M-Robo Inc.) · v1.4 · 2026-12-19

---

<a id="zh"></a>

# 玩家的下一步——用马尔可夫模型读游戏行为

![博士、助手、果蝇研究员、算盘宝看着显示器上行为记录的实验室场景](assets/og_mk.jpg)

> 要预测玩家的下一步行动，该记住多少过去？

这是用马尔可夫模型预测游戏玩家下一步行动的 **AI 实验室解说仪表板**。由博士、助手(Haru)、果蝇研究员、算盘宝主持，所有实验都可以在浏览器中直接运行。

- **直接查看:** https://adminmrobo.github.io/markov_player/index.zh.html
- **仪表板:** [https://adminmrobo.github.io/markov_player/markov_player.zh.html](https://adminmrobo.github.io/markov_player/markov_player.zh.html)

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 点击页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅即可选择。所选语言会记录在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为支持的语言，将自动转到对应语言版。若通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 步骤 | 内容 | 亲手体验的内容 |
|---|---|---|
| 格斗舞台 | 助手(Haru)以攻击·防御·闪避·技能行动，博士按模型预测进行防守 | 比较 0 阶·1 阶·2 阶模型的挡住比例 |
| ① 频率模型 | 只选最常做的行动的 0 阶基准线 | 行动频率条形图，行动示例 |
| ② 一阶马尔可夫 | 用当前行动决定下一步的 4×4 转移表，无记忆性 | 转移表热力图 |
| 矩阵 | 把转移表反复相乘：π₀ × Pⁿ，长期分布，吸收状态 | 乘法次数滑块，新增·活跃·休眠·流失 100 人的流动 |
| ③ 二阶马尔可夫 | 把(前一步，当前)一对作为状态合并后，又恢复无记忆性 | 同样是"攻击"，概率会随前一步不同而变化 |
| ④ 高阶与空格子 | 三阶表 256 格与数据不足 | 学习记录 60~5,000 条滑块 |
| 对决 | 果蝇研究员(二阶) 对 算盘宝(三阶)，记录 150 条 | 先自己猜，再看结果 |
| ⑤ 条件概率·贝叶斯 | 四个概念对比，颠倒条件，游戏风格推断，用先验信念填补空格子 | 3 个实验 |
| ⑥ 卡尔曼滤波比较 | 按"状态是否可见 / 状态值"两项标准整理马尔可夫链·HMM·卡尔曼滤波 | 用抖动的位置推断对方角色位置 |
| 现场检查 | 用于真实游戏日志时的 9 项检查，以及两项实际研究 | — |
| 知识索引·数据包 | 92 个概念 · 120 个关系，搜索与迷你图 | JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP 下载 |

包含 14 道确认测验与术语气泡。

## 文件

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html` 无需外部文件即可打开(仅字体从 Google Fonts 加载)。下载后双击即可。

## 数据与准确性

- 玩家记录(学习 60~5,000 条、考试 4,000 条)是用固定种子生成的 **玩具数据**，并非真实游戏日志。
- 新增·活跃·休眠·流失的表以及卡尔曼滤波实验中的位置、噪声也都是为说明而设定的值。
- 页面上的命中率、对决结果、人数、误差都是由这些值计算得出的结果。
- "在实际研究中"提到的两项研究使用的是隐马尔可夫模型(HMM)，其数据与模型与本页实验不同。

## 出处

1. Markov, A. A. (1906)。关于相互依赖的数值的大数定律扩展的首篇论文。（原题与发表刊物待核实）
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## 引用

> 安尚善（Ahn Sangsun）（2026）。玩家的下一步——用马尔可夫模型解读游戏行为。AI 实验室解说仪表板，v1.4。

## 角色与版权

博士、助手（Haru）、果蝇研究员、算盘宝（外文版 AbaBot）的名字、设定与画作版权归作者 **安尚善（个人）** 所有，未经许可不得使用。角色画作采用 [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) 角色包 1.3（@5269662），格斗场景动作采用同一仓库中的 [动作·服装库](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) fight 1.4（Haru A3·A6·A11，博士 D3·D7·D11）。

---

撰文：安尚善（M-Robo 公司 CEO）· v1.4 · 2026-12-19

---

<a id="ja"></a>

# プレイヤーの次の一手 — マルコフモデルで読むゲームの行動

![博士、助手、ショウジョウバエ研究員、アバボットがモニターの行動記録の列を見つめる研究室の場面](assets/og_mk.jpg)

> 次の行動を当てるには、過去をどれくらい覚えておくべきか？

ゲームプレイヤーの次の行動をマルコフモデルで予測する**AI研究室 解説ダッシュボード**です。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/markov_player/index.ja.html
- **ダッシュボード:** [https://adminmrobo.github.io/markov_player/markov_player.ja.html](https://adminmrobo.github.io/markov_player/markov_player.ja.html)

## 言語

このシリーズは、韓国語の原本と外国語版6つで見られます。

- 選び方: 画面上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 段階 | 内容 | 自分で動かすこと |
|---|---|---|
| 格闘ステージ | 助手（ハル）が攻撃・防御・回避・スキルで動き、博士がモデルの予測どおりに防ぐ | 0次・1次・2次モデルで防いだ割合を比較 |
| ① 頻度モデル | 最も頻繁な行動だけを選ぶ0次の基準線 | 行動頻度のバー、行動で見る |
| ② 1次マルコフ | いまの行動で次を決める4×4の遷移表、無記憶性 | 遷移表のヒートマップ |
| 行列 | 遷移表を何度も掛ける: π₀ × Pⁿ、定常分布、吸収状態 | 掛ける回数のスライダー、新規・活動・休眠・離脱100人の流れ |
| ③ 2次マルコフ | (直前, いま) の組を状態にまとめると、また無記憶になる | 同じ「攻撃」でも、直前によって変わる確率 |
| ④ 高次と空きマス | 3次の表256マスとデータ不足 | 学習記録60〜5,000個のスライダー |
| 対決 | ショウジョウバエ研究員（2次）対アバボット（3次）、記録150個 | 先に当ててから結果を見る |
| ⑤ 条件付き確率・ベイズ | 四つの概念の比較、条件の入れ替え、プレイスタイル推定、事前の信念で空きマスを埋める | 実験3つ |
| ⑥ カルマンフィルタの比較 | マルコフ連鎖・HMM・カルマンフィルタを「状態が見えるか / 状態の値」の二つの基準で整理 | 揺れる位置から相手キャラクターの位置を推定 |
| 現場チェック | 実際のゲームログに使うときの9つのチェック、実際の研究二つ | — |
| 知識索引・パッケージ | 概念92個・関係120個、検索とミニグラフ | JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP のダウンロード |

確認クイズ14問と用語の吹き出しがあります。

## ファイル

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html`は外部ファイルなしで開けます（フォントだけGoogle Fontsから読み込み）。ダウンロードしてダブルクリックしても構いません。

## データと正確性

- プレイ記録（学習60〜5,000個、試験4,000個）は、シードを固定して作った**おもちゃデータ**です。実際のゲームログではありません。
- 新規・活動・休眠・離脱の表とカルマンフィルタ実験の位置・ノイズも、説明のために決めた値です。
- 画面の的中率、対決の結果、人数、誤差は、すべてこれらの値から計算した結果です。
- 「実際の研究では」の二つの研究は隠れマルコフモデル（HMM）を使っており、このページの実験とはデータ・モデルが異なります。

## 出典

1. Markov, A. A. (1906). First paper extending the law of large numbers to dependent variables. (Original title and venue: to be confirmed)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## Citation

> Ahn Sangsun (2026). The player's next move — reading game behavior with a Markov model. AI研究室 解説ダッシュボード, v1.4.

## Characters and copyright

The names, settings, and illustrations of 博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボット (foreign-language edition: AbaBot) belong to the copyright holder **Ahn Sangsun (individual)**, and may not be used without permission. Character illustrations use [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) Character Pack 1.3 (@5269662); fight-stage motions use the fight 1.4 set (ハル A3・A6・A11, 博士 D3・D7・D11) from the [Motion & Costume Library](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) in the same repository.

---

Text · Ahn Sangsun (株式会社M-Robo 代表) · v1.4 · 2026-12-19

---

<a id="uz"></a>

# O‘yinchining keyingi harakati — Markov modeli bilan o‘yin xatti-harakati

![Doktor, yordamchi, meva pashshasi tadqiqotchisi va AbaBot monitordagi harakat yozuvlari qatorini kuzatayotgan laboratoriya sahnasi](assets/og_mk.jpg)

> Keyingi harakatni to‘g‘ri topish uchun o‘tmishni qancha eslash kerak?

O‘yinchining keyingi harakatini Markov modeli bilan bashorat qiluvchi **AI laboratoriyasi tushuntirish paneli**. Doktor · yordamchi (Haru) · meva pashshasi tadqiqotchisi · AbaBot olib boradi, barcha tajribalarni brauzerda o‘zingiz ishga tushirishingiz mumkin.

- **Bu yerda ko‘rish:** https://adminmrobo.github.io/markov_player/index.uz.html
- **Panel:** [https://adminmrobo.github.io/markov_player/markov_player.uz.html](https://adminmrobo.github.io/markov_player/markov_player.uz.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko‘rish mumkin.

- Tanlash: sahifa tepasidagi menyudagi 🌐 til tanlash qutisi yoki o‘ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nashrga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda bevosita ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko‘rish |
|---|---|---|
| 한국어 | `index.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko‘rish](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## Tarkib

| Bosqich | Mazmun | Qo‘lda sinab ko‘rish |
|---|---|---|
| Jang maydoni | Yordamchi (Haru) hujum·himoya·qochish·mahorat bilan harakat qiladi, doktor model bashoratiga ko‘ra to‘sadi | 0-, 1- va 2-tartib modellar bilan to‘silgan ulushni solishtirish |
| ① Chastota modeli | Eng ko‘p bajariladigan harakatni tanlaydigan 0-tartibli asos | Harakat chastota ustunlari, harakat ko‘rinishida |
| ② 1-tartib Markov | Hozirgi harakat bilan keyingisini belgilaydigan 4×4 o‘tish jadvali, xotirasizlik | O‘tish jadvali issiqlik xaritasi |
| matritsa | O‘tish jadvalini ko‘p marta ko‘paytirish: π₀ × Pⁿ, uzoq muddatli taqsimot, yutuvchi holat | Ko‘paytirish soni suriltirgichi, 100 kishining oqimi: yangi·faol·uyqu·ketgan |
| ③ 2-tartib Markov | (oldingi, hozirgi) juftligini holat qilib birlashtirsak yana xotirasiz bo‘ladi | Bir xil “hujum”, lekin oldingi harakatga qarab boshqacha ehtimol |
| ④ Yuqori tartib va bo‘sh joy | 3-tartib jadvalining 256 katagi va ma’lumot yetishmasligi | O‘quv yozuvlari 60–5 000 suriltirgichi |
| Bellashuv | Meva pashshasi tadqiqotchisi (2-tartib) va AbaBot (3-tartib), 150 yozuv | Avval o‘zingiz taxmin qiling, keyin natijani ko‘ring |
| ⑤ Shartli ehtimollik · Bayes | To‘rt tushuncha taqqoslash, shartni almashtirish, o‘yin uslubini baholash, oldindan ishonch bilan bo‘sh joyni to‘ldirish | 3 ta tajriba |
| ⑥ Kalman filtri taqqoslash | Markov zanjiri · HMM · Kalman filtri “holat ko‘rinadimi / holat qiymati” ikki mezon bilan | Tebranuvchi joy bilan raqib personaj joyini baholash |
| Amaliy tekshiruv | Haqiqiy o‘yin logida qo‘llashda 9 ta tekshiruv, haqiqiy ikki tadqiqot | — |
| Bilimlar indeksi · to‘plam | 92 tushuncha · 120 bog‘lanish, qidiruv va mini grafik | JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP yuklab olish |

14 ta tekshiruv savoli va atamalar uchun izohlar mavjud.

## Fayllar

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html` tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts’dan). Yuklab olib, ikki marta bosib ochsa ham bo‘ladi.

## Ma’lumotlar va aniqlik

- O‘yin yozuvlari (o‘quv 60–5 000, sinov 4 000) urug‘ qiymati belgilangan **o‘yinchoq ma’lumotlar**. Haqiqiy o‘yin logi emas.
- Yangi·faol·uyqu·ketgan jadvali va Kalman filtri tajribasidagi joy va shovqin ham tushuntirish uchun belgilangan qiymatlar.
- Ekrandagi aniqlik, bellashuv natijasi, odamlar soni va xato shu qiymatlardan hisoblangan natijalar.
- “Haqiqiy tadqiqotda” ko‘rsatilgan ikki tadqiqot yashirin Markov modelidan (HMM) foydalangan, bu sahifadagi tajriba, ma’lumot va model boshqacha.

## Manba

1. Markov, A. A. (1906). Birbiriga bogʻliq qiymatlarga katta sonlar qonunini kengaytirgan birinchi maqola. (Asl nomi va chop etilgan jurnali tekshirilishi kerak)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## Iqtibos

> Ahn Sangsun (2026). O‘yinchining keyingi yurishi — Markov modeli orqali o‘yin xatti-harakati. AI laboratoriyasi tushuntirish paneli, v1.4.

## Qahramonlar va mualliflik huquqi

Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot (xorijiy nashrda AbaBot) nomlari, sozlamalari va rasmlari huquq egasi **Ahn Sangsun (shaxsan)** ga tegishli va ruxsatsiz foydalanib bo‘lmaydi. Qahramon rasmlari uchun [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) qahramon to‘plami 1.3 (@5269662), jang sahnasidagi harakatlar uchun esa o‘sha omborning [harakat va kiyim kutubxonasi](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) fight 1.4 (Haru A3·A6·A11, Doktor D3·D7·D11) ishlatiladi.

---

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · v1.4 · 2026-12-19

---

<a id="ru"></a>

# Следующий ход игрока — игровое поведение через марковскую модель

![Доктор, ассистент, исследователь-дрозофила и АбаБот смотрят на строку записи ходов на мониторе](assets/og_mk.jpg)

> Чтобы угадать следующее действие игрока, сколько прошлого нужно помнить?

**Панель «AI-лаборатория»** — пояснение о предсказании следующего действия игрока марковской моделью. Ведут Доктор, ассистент (Хару), исследователь-дрозофила и АбаБот; все эксперименты можно запускать прямо в браузере.

- **Открыть:** https://adminmrobo.github.io/markov_player/index.ru.html
- **Панель:** [https://adminmrobo.github.io/markov_player/markov_player.ru.html](https://adminmrobo.github.io/markov_player/markov_player.ru.html)

## Язык

Эта серия доступна на корейском (оригинал) и ещё на шести языках.

- Как выбрать: в меню вверху страницы — выпадающий список 🌐 языка, или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается его версия. Если вы зашли по адресу переводной версии — она открывается как есть.
- Чтобы сразу открыть нужный язык, допишите к адресу `?lang=en` и т. п.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Файл | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## Структура

| Этап | Содержание | Что делать самому |
|---|---|---|
| Арена боя | Ассистент (Хару) ходит атакой, защитой, уклонением и навыком, Доктор блокирует согласно прогнозу модели | Сравнение доли блоков для моделей 0, 1 и 2 порядка |
| ① Частотная модель | Базовая линия 0-го порядка: всегда выбирает самое частое действие | Столбцы частот действий, действия как ходы |
| ② Марков 1-го порядка | Таблица переходов 4×4: следующее определяется текущим действием, отсутствие памяти | Тепловая карта таблицы переходов |
| матрица | Многократное умножение таблицы: π₀ × Pⁿ, стационарное распределение, поглощающее состояние | Ползунок числа умножений, поток 100 игроков: новички, активные, спящие, ушедшие |
| ③ Марков 2-го порядка | Если состояние — пара (предыдущий, текущий), снова выполняется отсутствие памяти | Одно и то же «атака» даёт разные вероятности в зависимости от предыдущего хода |
| ④ Порядок выше и пустые ячейки | Таблица 3-го порядка на 256 ячеек и нехватка данных | Ползунок числа обучающих записей 60–5 000 |
| Поединок | Исследователь-дрозофила (2-й порядок) против АбаБота (3-й порядок), 150 записей | Сначала угадайте, затем откройте результат |
| ⑤ Условная вероятность и Байес | Сравнение четырёх понятий, обращение условия, оценка стиля игры, заполнение пустых ячеек априорным убеждением | 3 эксперимента |
| ⑥ Сравнение с фильтром Калмана | Цепь Маркова · HMM · фильтр Калмана по двум признакам: «состояние видно» и «значение состояния» | Оценка положения соперника по шумным измерениям |
| Проверка на практике | 9 пунктов проверки перед применением к реальным игровым логам, два реальных исследования | — |
| Индекс знаний и пакет | 92 понятия · 120 связей, поиск и мини-граф | Скачивание JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP |

14 вопросов для проверки и всплывающие подсказки по терминам.

## Файлы

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html` открывается без внешних файлов (шрифты загружаются из Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Игровые записи (обучение 60–5 000, тест 4 000) созданы с фиксированным зерном и являются **игрушечными данными**, а не реальными игровыми логами.
- Таблица новичков/активных/спящих/ушедших и шум и положения в эксперименте с фильтром Калмана также заданы для пояснения.
- Точность, результаты поединка, числа игроков и ошибки на экране вычислены из этих значений.
- Два исследования из раздела «В реальных исследованиях» использовали скрытые марковские модели (HMM), а данные и модели этой страницы отличаются.

## Источник

1. Markov, A. A. (1906). Первая статья, в которой закон больших чисел распространён на зависимые величины. (оригинальное название и журнал требуют проверки)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## Цитирование

> Ahn Sangsun (2026). Следующий ход игрока — читаем поведение в игре через марковскую модель. Панель-пояснение «AI-лаборатория», v1.4.

## Персонажи и авторское право

Имена, описания и изображения Доктора · ассистента (Хару) · Исследователя-дрозофилы · АбаБота (AbaBot в иностранных версиях) принадлежат автору **Ahn Sangsun (частное лицо)** и не могут использоваться без разрешения. Изображения персонажей взяты из [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions), набор персонажей 1.3 (@5269662), а движения боевой сцены — из [библиотеки движений и костюмов](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) того же репозитория, fight 1.4 (Хару A3·A6·A11, Доктор D3·D7·D11).

---

Текст · Ahn Sangsun (генеральный директор M-Robo) · v1.4 · 2026-12-19

---

<a id="vi"></a>

# Nước đi kế tiếp của người chơi — đọc hành vi trò chơi bằng mô hình Markov

![Tiến sĩ, trợ lý, Nhà nghiên cứu Ruồi giấm và AbaBot nhìn các dòng nhật ký hành động trên màn hình trong phòng thí nghiệm](assets/og_mk.jpg)

> Để đoán đúng hành động tiếp theo, ta nên nhớ quá khứ bao lâu?

**Bảng giải thích Phòng thí nghiệm AI** dự đoán hành động tiếp theo của người chơi trò chơi bằng mô hình Markov. Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, và mọi thí nghiệm đều chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/markov_player/index.vi.html
- **Bảng giải thích:** [https://adminmrobo.github.io/markov_player/markov_player.vi.html](https://adminmrobo.github.io/markov_player/markov_player.vi.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: dùng hộp 🌐 Ngôn ngữ ở menu trên cùng, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu trình duyệt dùng ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/markov_player/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| Bước | Nội dung | Phần tự thực hành |
|---|---|---|
| Đấu trường | Trợ lý (Haru) di chuyển bằng tấn công, phòng thủ, né tránh và kỹ năng; Tiến sĩ đỡ theo dự đoán của mô hình | So sánh tỷ lệ đỡ được của mô hình bậc 0, 1, 2 |
| ① Mô hình tần suất | Đường cơ sở bậc 0 chỉ chọn hành động xuất hiện nhiều nhất | Biểu đồ cột tần suất hành động, xem theo hành động |
| ② Markov bậc 1 | Bảng chuyển 4×4 quyết định tiếp theo bằng hành động hiện tại, không có trí nhớ | Bản đồ nhiệt bảng chuyển |
| ma trận | Nhân bảng chuyển nhiều lần: π₀ × Pⁿ, phân bố dài hạn, trạng thái hấp thụ | Thanh trượt số lần nhân, luồng 100 người mới/hoạt động/ngủ đông/rời bỏ |
| ③ Markov bậc 2 | Nhóm cặp (trước, hiện tại) thành trạng thái thì lại không có trí nhớ | Cùng là 'tấn công' nhưng xác suất đổi theo hành động trước |
| ④ Bậc cao và ô trống | Bảng bậc 3 có 256 ô và thiếu dữ liệu | Thanh trượt số nhật ký học 60~5.000 |
| Đối đầu | Nhà nghiên cứu Ruồi giấm (bậc 2) đấu AbaBot (bậc 3), 150 nhật ký | Đoán trước rồi xem kết quả |
| ⑤ Xác suất có điều kiện · Bayes | So sánh bốn khái niệm, đảo điều kiện, ước lượng phong cách chơi, làm đầy ô trống bằng niềm tin tiên nghiệm | 3 thí nghiệm |
| ⑥ So sánh bộ lọc Kalman | Sắp xếp chuỗi Markov · HMM · bộ lọc Kalman theo hai tiêu chí "trạng thái có nhìn thấy không / giá trị trạng thái" | Ước lượng vị trí nhân vật đối thủ từ vị trí bị rung |
| Kiểm tra thực tế | 9 điểm cần kiểm tra khi dùng nhật ký game thật, hai nghiên cứu thực tế | — |
| Chỉ mục tri thức · gói | 92 khái niệm · 120 quan hệ, tìm kiếm và đồ thị mini | Tải xuống JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS · ZIP |

Có 14 câu hỏi kiểm tra và bong bóng giải thích thuật ngữ.

## Tệp

```
index.html             표지와 목차
markov_player.html     대시보드 (한 파일, 그림·데이터·코드 포함)
assets/                표지·공유용 그림 (og_mk.jpg, thumb_mk.webp 등)
docs/IMG_markov_player.md   이미지 제작 명세서 (프롬프트 포함)
docs/review_log.json        페르소나 검수 기록
```

`markov_player.html` mở được mà không cần tệp ngoài (chỉ tải phông chữ từ Google Fonts). Có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Nhật ký chơi (học 60~5.000, kiểm tra 4.000) là **dữ liệu đồ chơi** tạo bằng hạt giống cố định. Không phải nhật ký game thật.
- Bảng số chuyển đổi trạng thái người mới/hoạt động/ngủ đông/rời bỏ và vị trí, nhiễu của thí nghiệm bộ lọc Kalman cũng là giá trị đặt ra để minh họa.
- Tỷ lệ đoán đúng, kết quả đối kháng, số người và sai số trên màn hình đều được tính từ các giá trị này.
- Hai nghiên cứu nêu ở "Trong nghiên cứu thực tế" dùng mô hình Markov ẩn (HMM), dữ liệu và mô hình khác với thí nghiệm trên trang này.

## Nguồn

1. Markov, A. A. (1906). Bài báo đầu tiên mở rộng định luật số lớn cho các đại lượng phụ thuộc lẫn nhau. (Cần kiểm tra tên gốc và nơi xuất bản.)
2. Shannon, C. E. (1948). A Mathematical Theory of Communication. *Bell System Technical Journal*.
3. Brin, S., & Page, L. (1998). The Anatomy of a Large-Scale Hypertextual Web Search Engine. *Computer Networks and ISDN Systems*.
4. Bayes, T. (1763). An Essay towards solving a Problem in the Doctrine of Chances. *Philosophical Transactions of the Royal Society of London*, 53, 370–418.
5. Matsumoto, Y., & Thawonmas, R. (2004). MMOG Player Classification Using Hidden Markov Models. *ICEC 2004*, LNCS 3166, 429–434.
6. Bunian, S., Canossa, A., Colvin, R. C., & Seif El-Nasr, M. (2017). Modeling Individual Differences in Game Behavior Using HMM. *AIIDE-17*, 158–164.
7. Kalman, R. E. (1960). A New Approach to Linear Filtering and Prediction Problems. *Journal of Basic Engineering*, 82(1), 35–45. doi:10.1115/1.3662552

## Trích dẫn

> Ahn Sangsun (2026). Nước đi tiếp theo của người chơi — đọc hành vi trong trò chơi bằng mô hình Markov. Bảng giải thích Phòng thí nghiệm AI, v1.4.

## Nhân vật và bản quyền

Tên, thiết lập và hình ảnh của Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot (bản tiếng nước ngoài: AbaBot) thuộc về tác giả **Ahn Sangsun (cá nhân)** và không được sử dụng khi chưa được phép. Hình nhân vật lấy từ gói nhân vật 1.3 (@5269662) của [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions); động tác sân đấu lấy từ thư viện động tác·trang phục [fight 1.4](https://adminmrobo.github.io/fruitfly-lab-expressions/motions.html) cùng kho đó (Haru A3·A6·A11, Tiến sĩ D3·D7·D11).

---

Nội dung · Ahn Sangsun (Giám đốc điều hành M-Robo) · v1.4 · 2026-12-19
