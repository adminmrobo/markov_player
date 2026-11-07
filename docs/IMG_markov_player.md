# 「플레이어의 다음 수」 이미지 제작 명세서 (v1.2)

| 항목 | 내용 |
|---|---|
| 페이지 | markov_player.html v1.2 (시리즈 번호 미정) |
| 모드 / 주 앵커 | 교과서 / D 생활·현장: 연구실 안 게임 코너 |
| 시즌 | 기본 |
| 캐릭터 팩 | 캐릭터 팩 1.3 (fruitfly-lab-expressions @ 5269662). 주판봇 v2 그림 |
| 대결 | "기억은 깊을수록 좋을까?" (기록 150개, 2차 vs 3차) → 결과 F, 차이 0.077 (7.7%p) |
| 새로 그릴 그림 | P1 2장 · P2 4장 · P3 1장 → **모두 받음 (2026-11-07)**, 페이지 v1.2에 반영 |
| 그림이 없을 때 | 페이지는 팩 표정 그림과 캔버스 그림으로 이미 완성 상태 |

## 1. 그림체와 고정 외형
- 스타일: 캐릭터 팩 18-3 (16비트 RPG 픽셀아트, 굵은 외곽선, 2~3단계 명암)
- 고정 외형: 캐릭터 팩 18-4 표 그대로. 키 순서는 박사 ≥ 조수 > 주판봇 > 초파리 (키 비율 1.00 · 0.90 · 0.72 · 0.41)
- 주판봇은 베이지색 상자형 CRT 몸체, 짙은 초록 화면에 민트 픽셀 눈·입, 주판알이 달린 짧은 안테나, 회색 마디형 팔, 무한궤도 두 개, 소품은 나무 주판이다.
- **쓰지 않는 것:** 흰 둥근 머리, 노란 눈, 공 모양 안테나, 가슴 표시등, 공중 부유, 금화. 회사 캐릭터 Money-Robo의 특징이므로 참고 이미지로도 올리지 않는다.
- 이 페이지 장소: 밤의 연구실 한쪽의 게임 코너. 넓은 모니터에 행동 기록이 색 칸(빨강·파랑·초록·분홍)으로 한 줄 이어지고, 책상에 상표 없는 게임 패드, 벽 쪽에 시험관 선반.
- 장소 영어 묘사: *a gaming corner inside the same night lab world, a wide monitor showing a single row of blank colored square tiles in red, blue, green and magenta like a move history, a generic unbranded game controller on the desk, test tube racks against the wall, purple lab light spilling in from the left*
- 초파리 생물학 소품(현미경, 사육병, 뇌 점구름)은 넣지 않는다 (D 앵커).

**영어 외형 묘사 (캐릭터 팩 18-4, 프롬프트에 그대로)**
- 박사: *chibi scientist, thin teal rectangular glasses, spiky black hair with one white streak, small ponytail at the back, white lab coat over black vest and tie*
- 조수: *girl researcher, long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans*
- 초파리 연구원: *anthropomorphic fruit fly researcher, black body, big red compound eyes, blue helmet with a gold stripe and pink and blue cables, white lab coat over a black vest, black gloves, transparent wings*
- 주판봇: *boxy beige retro CRT-monitor robot, dark green screen face with mint pixel eyes and mouth, short antenna topped with a red-brown abacus bead, gray segmented arms, two small tank treads, holding a wooden abacus*

## 2. 필요한 그림 전체

| # | 키 | 판 | 크기 | 상태 | 우선 | 들어가는 곳 | 대신 쓰는 그림 |
|---|---|---|---|---|---|---|---|
| 1 | bg_mk ✓ | F | 1920×720 | 새로 | P1 | 히어로 배경 (자리 있음: 왼쪽 글자 쪽은 어둡게 덮음) | CSS 벌집 무늬 |
| 2 | sc_mk_hero ✓ | E | 1200×800 | 새로 | P1 | 히어로 무대 (자리 있음: 그림이 오면 캔버스 대신 표시) | 캔버스 개략 그림 (팩 표정 4장 합성) |
| 3 | cut_mk_lv3 ✓ | G | 960×540 | 새로 | P2 | ③칸 컷: 콤보를 읽는 장면 (자리 있음) | ③칸 SVG 상자 그림 |
| 4 | cut_mk_bayes ✓ | G | 960×540 | 새로 | P2 | ⑤칸 컷: 믿음 고치기 (자리 있음) | 컷 생략 |
| 5 | sc_mk_outro ✓ | E | 1200×800 | 새로 | P2 | 아웃트로 (자리 있음) | sc_mk_hero |
| 6 | thumb_mk ✓ | I | 600×400 | 새로 (bg_mk 자르기) | P2 | 목차 카드 | 색 카드 |
| 7 | og_mk ✓ | K | 1200×630 | 새로 | P3 | 공유 미리보기 | 없음 |
| — | 표정 17키 | A~D | 96 | **팩에 있음** | — | 아래 표 | 기본 표정 → 픽셀 지도 |

**팩에서 가져다 쓴 표정 (17키, 그림 19장, 89.9 KB)**

| 자리 | 박사 | 조수 | 초파리 | 주판봇 |
|---|---|---|---|---|
| 히어로 대화창 | doc_think | asst_smile | fly_point | robo_coin |
| 등장인물 | doc_front | asst_smile | fly_clip | robo_smile |
| 본문 말풍선 | ③ doc_magic | ② asst_firm | ① fly_point | ④ robo_wow · ⑤ robo_calc |
| 대결 전 | — | — | fly_point (좌우 뒤집음) | robo_coin |
| 대결 후 (F) | doc_judge | asst_spark | fly_arms | robo_sigh |
| 아웃트로 | doc_front | asst_smile | fly_arms | robo_sigh |
| 꾸러미 | — | asst_report | — | — |

대결 결과 F, 차이 7.7%p이므로 결과 후 표정은 캐릭터 팩 5-8의 "초파리 승" 줄을 따른다. 옛 키 `asst_ledger`는 `asst_report`로 바꿨다.

## 3. 새로 그릴 그림 상세

공통 문장 (모든 프롬프트 앞):
```
16-bit RPG style pixel art, bold dark outline, 2–3 tone shading, small highlights, consistent with the reference images, cozy night laboratory mood, purple light, soft magenta and green fluorescent accents
```
공통 금지 (모든 프롬프트 끝):
```
no text, no letters, no numbers, no logos, no weapons, no cigarettes, no alcohol, no blood, no real brands, no white round robot, no yellow robot eyes, no floating robot, no gold coins
```

### 3-1. `bg_mk` — 게임 코너가 있는 밤의 연구실
| 항목 | 내용 |
|---|---|
| 판 · 크기 | F · 1920×720 |
| 구도 | 왼쪽 45%는 어두운 벽과 바닥만, 오른쪽에 모니터·책상·시험관 선반. 인물 없음 |
| 소품 | 색 칸이 한 줄로 이어진 모니터, 상표 없는 게임 패드, 시험관 선반 (글자 없음) |
| 빛·분위기 | 남보라 어둠, 모니터의 청록·분홍 빛이 책상에 번짐 |
| 대체 글 (alt) | 색 칸 기록이 떠 있는 모니터가 놓인 밤의 연구실 게임 코너 |

```
{공통 문장}, wide 8:3 background, left side simple and calm for title text, details on the right, a gaming corner inside the same night lab world, a wide monitor showing a single row of blank colored square tiles in red, blue, green and magenta like a move history, a generic unbranded game controller on the desk, test tube racks against the wall, purple lab light spilling in from the left, no characters, {공통 금지}
```

### 3-2. `sc_mk_hero` — 넷이 행동 기록 줄을 바라보는 장면 (결과 전)
| 항목 | 내용 |
|---|---|
| 판 · 크기 | E · 1200×800 |
| 구도 | 가운데 뒤 모니터(색 칸 줄, 마지막 칸 하나만 빈 상자로 빛남). 왼쪽 초파리가 오른쪽을 보며 가리킴, 오른쪽 주판봇이 왼쪽을 보며 주판알을 들어 보임, 박사는 가운데 뒤에서 턱에 손, 조수는 오른쪽 옆에서 검지를 세움. 중요한 것은 위쪽 62% 안 |
| 표정·몸짓 | fly_point, robo_coin, doc_think, asst_report |
| 피할 것 | 승패 암시, 글자, Money-Robo 특징 |
| 대체 글 (alt) | 네 캐릭터가 모니터의 행동 기록 줄과 비어 있는 다음 칸을 바라보는 연구실 장면 |

```
{공통 문장}, 3:2 landscape scene, medium brightness, a gaming corner inside the same night lab world with a wide monitor at the back center showing a row of blank colored square tiles in red, blue, green and magenta ending in one empty glowing square, chibi scientist, thin teal rectangular glasses, spiky black hair with one white streak, small ponytail at the back, white lab coat over black vest and tie, standing at the back center with a hand on his chin, anthropomorphic fruit fly researcher, black body, big red compound eyes, blue helmet with a gold stripe and pink and blue cables, white lab coat over a black vest, black gloves, transparent wings, on the left looking right and pointing with one eye narrowed, boxy beige retro CRT-monitor robot, dark green screen face with mint pixel eyes and mouth, short antenna topped with a red-brown abacus bead, gray segmented arms, two small tank treads, holding a wooden abacus, on the right looking left with a sly grin holding up one shiny abacus bead, girl researcher, long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans, at the right side raising one index finger, height order scientist ≥ girl > robot > fruit fly, nobody looks like they are winning, {공통 금지}
```

### 3-3. `cut_mk_lv3` — 두 수를 기억하는 콤보 읽기
| 항목 | 내용 |
|---|---|
| 판 · 크기 | G · 960×540 |
| 구도 | 왼쪽 조수가 모니터를 가리킴. 모니터에 파랑 칸과 빨강 칸 두 개가 하나의 둥근 테두리로 묶여 있고, 화살표가 분홍 칸 하나로 이어짐 |
| 대체 글 (alt) | 조수가 두 행동을 하나로 묶은 상자가 다음 행동으로 이어지는 화면을 가리키는 장면 |

```
{공통 문장}, 16:9 illustration panel, girl researcher, long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans, on the left with a firm look pointing at a monitor, the monitor shows a blue square and a red square enclosed together by one rounded green glowing outline, with an arrow leading to a single magenta square, {공통 금지}
```

### 3-4. `cut_mk_bayes` — 한 수마다 믿음 고치기 (⑤칸)
| 항목 | 내용 |
|---|---|
| 판 · 크기 | G · 960×540 |
| 구도 | 가운데 주판봇이 주판알을 튕기며 계산. 옆 모니터에 색 칸이 하나씩 늘어나고, 그 아래 막대 두 개(분홍·남색)의 길이가 한쪽으로 기울어 가는 모습. 오른쪽 위 초파리가 팔짱 끼고 지켜봄 |
| 표정·몸짓 | robo_calc 계열 (집중한 눈, 주판알을 튕김), fly_arms 계열 |
| 피할 것 | 글자, 숫자, 퍼센트 기호, 돈·지폐 그림 |
| 대체 글 (alt) | 주판봇이 주판을 튕기며 관측한 행동에 따라 두 막대의 길이가 바뀌는 화면을 보는 장면 |

```
{공통 문장}, 16:9 illustration panel, boxy beige retro CRT-monitor robot, dark green screen face with focused mint pixel eyes, short antenna topped with a red-brown abacus bead, gray segmented arms, two small tank treads, in the center flicking beads on a wooden abacus, next to it a monitor where a row of colored square tiles grows one by one and below it two horizontal bars in magenta and navy slowly shifting their lengths, anthropomorphic fruit fly researcher, black body, big red compound eyes, blue helmet with a gold stripe and pink and blue cables, white lab coat over a black vest, black gloves, transparent wings, at the upper right with arms crossed watching closely, {공통 금지}
```

### 3-5. `sc_mk_outro` — 결과 후 (F)
| 항목 | 내용 |
|---|---|
| 판 · 크기 | E · 1200×800 |
| 구도 | 앞쪽 왼쪽 초파리가 팔짱(승자), 그 옆 주판봇이 주판을 내리고 식은땀(인정하는 몸짓), 박사는 가운데 뒤에서 엄지를 세움, 조수는 오른쪽 끝에서 반짝이며 웃음 |
| 표정·몸짓 | fly_arms, robo_sigh, doc_judge, asst_spark |
| 피할 것 | 패자 조롱, 글자 |
| 대체 글 (alt) | 대결이 끝난 뒤 팔짱 낀 초파리 연구원과 식은땀 흘리는 주판봇, 엄지를 세운 박사와 웃는 조수 |

```
{공통 문장}, 3:2 landscape scene, medium brightness, a gaming corner inside the same night lab world, in the front left an anthropomorphic fruit fly researcher, black body, big red compound eyes, blue helmet with a gold stripe and pink and blue cables, white lab coat over a black vest, black gloves, transparent wings, standing proudly with arms crossed, next to it a boxy beige retro CRT-monitor robot, dark green screen face with dot eyes and a small sweat drop, short antenna topped with a red-brown abacus bead, gray segmented arms, two small tank treads, holding a wooden abacus lowered at its side, accepting the result calmly, chibi scientist, thin teal rectangular glasses, spiky black hair with one white streak, small ponytail at the back, white lab coat over black vest and tie, at the back center winking with a thumbs up, girl researcher, long pink hair with two round buns and a navy streak, blue eyes, white lab coat over lavender hoodie, jeans, at the far right laughing with sparkles, {공통 금지}
```

### 3-6. `thumb_mk` — 목차 카드
bg_mk를 3:2(600×400)로 잘라 모니터와 색 칸 줄이 가운데 오게 한다. 대체 글: "색 칸 기록이 떠 있는 게임 코너 모니터".

### 3-7. `og_mk` — 공유 미리보기 (P3)
sc_mk_hero를 1200×630으로 잘라 모니터와 초파리·주판봇이 함께 보이게 한다. 글자는 넣지 않는다. 대체 글: "모니터의 행동 기록을 바라보는 초파리 연구원과 주판봇".

## 4. 일관성 지침
- 참고 이미지: 캐릭터 팩 설정샷(단체 k01, 3면도 k02~k05, 키 비교 k12)과 주판봇 v2 기본 9종. archive/money_robo 폴더의 그림은 올리지 않는다
- 표정만 바꿀 때 추가 문장: *same character, same size and position, only change the facial expression and pose to ...*
- 투명 배경이 안 되면: *solid flat #00ff00 background*
- 행동 색은 페이지와 맞춘다: 공격 빨강 #f0604d, 방어 파랑 #82b8ff, 회피 초록 #5ee39c, 스킬 분홍 #d672d6
- 좌우: 박사·조수는 뒤집지 않는다. 초파리·주판봇은 뒤집어도 된다 (캐릭터 팩 C5)

## 5. 넘겨받은 뒤 처리
그림 파일 이름을 키와 같게 맞춰 주세요(예: `bg_mk.png`, `sc_mk_hero.png`). 다섯 장을 한꺼번에 받지 않아도 되고, 받은 것만 켜집니다.

`build_character_pack.py --ingest ./받은그림 --plates bg_mk=F,sc_mk_hero=E,cut_mk_lv3=G,cut_mk_bayes=G,sc_mk_outro=E --out received_mk`로 처리해 `Object.assign(SPRITE,{...})` 조각을 페이지에 넣고 다시 빌드한다. 그림 합계 400 KB 이하인지 확인한다.

## 6. 체크리스트
- [x] HTML의 모든 `data-img` 키가 팩에 있음 (17키, 빈 키 0)
- [x] 명세서의 장면·배경·컷 키 5개(bg_mk, sc_mk_hero, cut_mk_lv3, cut_mk_bayes, sc_mk_outro)에 자리가 있고, 가짜 그림으로 표시까지 시험함. thumb_mk·og_mk는 페이지 밖(목차 카드, 공유 미리보기)에서 씀
- [x] 대결 결과 후 표정이 5-8 "초파리 승" 줄과 일치
- [x] 결과 전 그림에 승패 암시 없음
- [x] 모든 프롬프트에 18-4 외형 묘사와 공통 금지 구절, Money-Robo 특징 금지 구절
- [x] 장소가 D 앵커와 일치
- [x] 장면·컷마다 대체 글
- [x] P1 2장 (6장 이하)

## 7. 매니페스트
```json
{
  "page": "markov_player",
  "version": "1.2",
  "anchor": "D:game-corner",
  "season": "default",
  "characterPack": {"version": "1.3", "commit": "5269662", "keys": ["doc_think","doc_front","doc_magic","doc_judge","asst_smile","asst_firm","asst_report","asst_spark","fly_point","fly_clip","fly_arms","fly_magnify","robo_coin","robo_smile","robo_wow","robo_sigh","robo_calc"]},
  "duel": {"result": "F", "gap": 0.077},
  "images": [
    {"key":"bg_mk","plate":"F","size":[1920,720],"status":"received","priority":"P1","slot":"hero-bg","fallback":"css","alt":"색 칸 기록이 떠 있는 모니터가 놓인 밤의 연구실 게임 코너"},
    {"key":"sc_mk_hero","plate":"E","size":[1200,800],"status":"received","priority":"P1","slot":"hero-stage","fallback":"canvas","alt":"네 캐릭터가 모니터의 행동 기록 줄과 비어 있는 다음 칸을 바라보는 연구실 장면"},
    {"key":"cut_mk_lv3","plate":"G","size":[960,540],"status":"received","priority":"P2","slot":"lv3","fallback":"svg","alt":"조수가 두 행동을 하나로 묶은 상자가 다음 행동으로 이어지는 화면을 가리키는 장면"},
    {"key":"cut_mk_bayes","plate":"G","size":[960,540],"status":"received","priority":"P2","slot":"bayes","fallback":"none","alt":"주판봇이 주판을 튕기며 관측한 행동에 따라 두 막대의 길이가 바뀌는 화면을 보는 장면"},
    {"key":"sc_mk_outro","plate":"E","size":[1200,800],"status":"received","priority":"P2","slot":"outro","fallback":"sc_mk_hero","alt":"대결이 끝난 뒤 팔짱 낀 초파리 연구원과 식은땀 흘리는 주판봇, 엄지를 세운 박사와 웃는 조수"},
    {"key":"thumb_mk","plate":"I","size":[600,400],"status":"received","priority":"P2","slot":"index-card","fallback":"color-card","alt":"색 칸 기록이 떠 있는 게임 코너 모니터"},
    {"key":"og_mk","plate":"K","size":[1200,630],"status":"received","priority":"P3","slot":"og","fallback":"none","alt":"모니터의 행동 기록을 바라보는 초파리 연구원과 주판봇"}
  ]
}
```
