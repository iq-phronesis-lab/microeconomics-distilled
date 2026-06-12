<div align="center">

# 🧭 Microeconomics Distilled

**"수요와 공급을 외우는 것과, 그 곡선들이 무엇의 집계인지 알고 시장이 실패하는 세 곳에서 규제와 사업 기회를 동시에 읽는 것은 다르다"**

<br/>

> *"경제학 용어를 아는 것과, 내 사업이 놓인 시장 구조·정보 비대칭·외부성을 진단하고 규제가 올 자리를 예측하는 것은 다르다"*

수요곡선이 사실은 WTP 분포의 집계이고 공급곡선이 한계비용의 집계라는 정체,
가치의 역설을 풀어낸 한계 혁명, 세금을 법적으로 누가 내든 경제적 부담은 탄력성이 정한다는 귀착의 원리,
그리고 레몬 시장·외부성·공공재라는 시장 실패 3종이 왜 규제의 존재 이유인지 —
**메커니즘과 깨지는 경계까지** 해부해 시장이라는 게임의 규칙을 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_2-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Topics](https://img.shields.io/badge/주제-7개_챕터-C9A227?style=flat-square)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Docs](https://img.shields.io/badge/Docs-37개-B8860B?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

경제학 입문서는 넘쳐납니다. 하지만 대부분은 **"용어를 정의"** 하는 데서 멈춥니다.
수요·공급 곡선을 그릴 줄은 알게 되는데, 그 곡선이 *무엇의 집계*인지, 어디서 *깨지는지*는 비어 있습니다.

이 레포는 암기가 아니라 **곡선의 정체**와 **시장이 실패하는 경계**를 모델과 한 몸으로 다룹니다.
시험 경제학이 아니라 진단 도구입니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "수요곡선은 우하향한다" | 수요곡선 = 고객들의 *WTP를 높은 순으로 줄 세운 것*(pricing의 분포가 시장 전체로 확장), "가격이 올랐다" = 분포의 *어디가* 움직였는가를 묻게 한다 |
| "한계효용 체감 때문에 가격이 낮다" | 물과 다이아몬드의 역설을 *총효용이 아니라 한계가 가격을 정한다*는 한 줄로 풀고, 같은 원리가 조업 중단·독점 가격으로 재등장함을 보인다 |
| "세금은 소비자에게 전가된다" | 법적 납부자를 바꿔도 결과가 동일함을 *수치 표로 직접 계산*, 부담 분할 = 탄력성의 역비율 — 비탄력적인 쪽이 더 낸다는 원리의 유도 |
| "레몬 시장은 정보 비대칭 때문이다" | 고품질 이탈 → 평균 하락 → 재이탈의 *나선을 시뮬레이션으로 재현*하고, 보증·인증·평판이 어떤 조건에서 나선을 멈추는지 명시 |
| "외부성은 정부가 교정해야 한다" | 코즈 정리(거래비용 0이면 소유권만으로 해결)와 *그 0이 아니기에 제도가 필요한 경계*를 함께, 피구세 vs 배출권의 두 가격표를 비교 |
| "경쟁하면 이윤이 0이 된다" | 초과이윤 → 진입 → 가격 하락 → 이윤 0의 *중력을 증명*하고, 이것이 곧 **해자가 필요한 이유**임을 strategy-moats로 잇는다 |
| 용어 카탈로그 | 깊게 다룬 37개 + numpy 시뮬레이션 + **반례 데이터베이스** + **규제 매핑**(시장 실패 유형 → 규제) |

> **이 레포의 존재 이유**: "시장에 맡기면 된다"도 "규제하면 된다"도 만능론이다. 이 레포는 *시장 실패 유형 → 도구 매핑*이라는 공학적 태도로, 규제가 올 자리와 사업 기회가 같은 지도 위에 있음을 보인다.

> **함께 보면 좋은 레포**: [pricing-distilled](https://github.com/phronesis-lab) — WTP 분포 직관과 병행하면 Chapter 1·2가 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![한계 혁명](https://img.shields.io/badge/🧭_Ch1-한계_혁명-D4AF37?style=for-the-badge)](./marginal-revolution/01-paradox-of-value.md)
[![탄력성과 잉여](https://img.shields.io/badge/🧭_Ch2-탄력성과_잉여-C9A227?style=for-the-badge)](./elasticity-and-surplus/01-elasticity-determinants.md)
[![생산과 비용](https://img.shields.io/badge/🧭_Ch3-생산과_비용-B8860B?style=for-the-badge)](./production-and-cost/01-marginal-average-cost.md)
[![시장 구조](https://img.shields.io/badge/🧭_Ch4-시장_구조-CD853F?style=for-the-badge)](./market-structure/01-perfect-competition.md)
[![정보 비대칭](https://img.shields.io/badge/🧭_Ch5-정보_비대칭-DAA520?style=for-the-badge)](./information-asymmetry/01-lemons-market.md)
[![외부성·공공재](https://img.shields.io/badge/🧭_Ch6-외부성·공공재-BDB76B?style=for-the-badge)](./externalities-and-public-goods/01-externalities.md)
[![실전](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./microeconomics-in-practice/01-map-of-regulation.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 한계 혁명

> **핵심 질문:** 곡선은 무엇의 집계이며, 가격을 정하는 것은 총량인가 한계인가?

<details>
<summary><b>가치의 역설, 수요·공급 곡선의 정체, 균형가격, 가격 통제까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 가치의 역설](./marginal-revolution/01-paradox-of-value.md) | 물과 다이아몬드 — *총효용이 아니라 한계효용*이 가격을 정한다는 발견, 한계 혁명이 푼 200년의 수수께끼 |
| [02. 수요곡선의 정체](./marginal-revolution/02-demand-curve-revealed.md) | 수요곡선 = *WTP 분포의 집계*(pricing 직결), "수요가 줄었다"의 정확한 의미 — 분포의 어디가 움직였는가 |
| [03. 공급곡선의 정체](./marginal-revolution/03-supply-curve-revealed.md) | 공급곡선 = *한계비용의 집계*, 공급자가 시장에 들어오고 나가는 문턱 |
| [04. 균형가격의 의미](./marginal-revolution/04-equilibrium-price.md) | 수급 일치가 아니라 *정보 집계 장치*(markets 연결) — 한계 구매자의 WTP ≈ 한계 공급자의 MC |
| [05. 가격 통제](./marginal-revolution/05-price-controls.md) | 최고가격제(품귀·암시장)·최저가격제(잉여·우회)의 메커니즘 — *의도와 결과의 분리* |

</details>

<br/>

### 🧭 Chapter 2: 탄력성과 잉여

> **핵심 질문:** 비용·세금·수수료의 부담은 명목이 정하는가, 탄력성이 정하는가?

<details>
<summary><b>탄력성의 결정 요인, 세금 귀착, 잉여, 사중손실, 보조금까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 탄력성의 결정 요인](./elasticity-and-surplus/01-elasticity-determinants.md) | 대체재·시간·예산 비중 — *탄력성을 추정하는 실전 절차*(pricing Ch6의 이론 측) |
| [02. 세금의 귀착](./elasticity-and-surplus/02-tax-incidence.md) | 법적 납부자 ≠ 경제적 부담자 — *비탄력적인 쪽이 부담한다*는 원리의 유도와 수치 계산 |
| [03. 잉여의 기하학](./elasticity-and-surplus/03-surplus-geometry.md) | 소비자·생산자 잉여 — 거래가 만드는 *이득의 측정* |
| [04. 사중손실](./elasticity-and-surplus/04-deadweight-loss.md) | 개입이 거래를 *증발시키는 비용* — 삼각형의 의미와 크기 결정 요인 |
| [05. 보조금의 경제학](./elasticity-and-surplus/05-subsidies.md) | 음의 세금 — 누구에게 흘러가나(귀착의 대칭), 보조금 사업의 구조 |

</details>

<br/>

### 🧭 Chapter 3: 생산과 비용

> **핵심 질문:** 가격을 정하는 비용은 평균인가 한계인가, 그리고 한계비용이 0이면 무엇이 변하는가?

<details>
<summary><b>한계·평균비용, 규모의 경제, 수확 체감, 조업 중단, 한계비용 0까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 한계비용과 평균비용](./production-and-cost/01-marginal-average-cost.md) | 두 곡선의 관계, 가격 결정에서 각각의 역할(ue 공헌이익의 이론 측) |
| [02. 규모의 경제](./production-and-cost/02-economies-of-scale.md) | 평균비용 하락의 원천과 한계(규모의 불경제), *최소효율규모*(moats 예고) |
| [03. 한계 수확 체감](./production-and-cost/03-diminishing-returns.md) | 고정 요소 위의 추가 투입 — 채용·서버·광고에 같은 곡선 |
| [04. 조업 중단의 결정](./production-and-cost/04-shutdown-decision.md) | 가격 < 평균가변비용의 기준 — *매몰비용 무시*의 미시경제(dec 직결) |
| [05. 한계비용 0의 경제](./production-and-cost/05-zero-marginal-cost.md) | 소프트웨어·콘텐츠의 특수성 — 가격 이론이 변형되는 곳(pricing 무료의 뿌리) |

</details>

<br/>

### 🧭 Chapter 4: 시장 구조

> **핵심 질문:** 내 시장은 완전경쟁인가 독점인가 독점적 경쟁인가 — 이윤의 운명이 여기서 갈린다

<details>
<summary><b>완전경쟁, 독점, 과점, 독점적 경쟁, 시장 지배력까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 완전경쟁이라는 벤치마크](./market-structure/01-perfect-competition.md) | 이윤이 0으로 수렴하는 메커니즘 — **해자가 필요한 이유의 증명**(moats 약속) |
| [02. 독점의 수학](./market-structure/02-monopoly-math.md) | MR < P의 유도, 독점 가격·생산량·사중손실, 독점이 정당한 경우(자연독점) |
| [03. 과점](./market-structure/03-oligopoly.md) | 소수의 전략적 상호작용 — 여기서 미시경제가 *게임이론에 바통을 넘긴다*(gt 예고) |
| [04. 독점적 경쟁](./market-structure/04-monopolistic-competition.md) | 차별화가 만드는 작은 독점들 — 브랜드·포지셔닝의 미시 기초(brand 연결) |
| [05. 시장 지배력](./market-structure/05-market-power.md) | 측정(HHI·러너 지수)과 규제(공정거래)의 논리, *플랫폼 시대의 재정의 논쟁* |

</details>

<br/>

### 🧭 Chapter 5: 시장 실패 I — 정보 비대칭

> **핵심 질문:** 정보를 모르면 시장은 왜 좋은 물건부터 쫓아내는가, 그리고 무엇이 그것을 막는가?

<details>
<summary><b>레몬 시장, 역선택 해법, 도덕적 해이, 주인-대리인, 실전, 플랫폼 해법까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 레몬 시장](./information-asymmetry/01-lemons-market.md) | Akerlof — 품질을 모르면 *좋은 물건이 쫓겨나는* 역선택의 유도 |
| [02. 역선택의 해법](./information-asymmetry/02-adverse-selection-solutions.md) | 신호(보증·브랜드)·선별(메뉴)·제3자 인증 — 각 해법의 작동 조건(gt 시그널링 예고) |
| [03. 도덕적 해이](./information-asymmetry/03-moral-hazard.md) | 계약 후 숨은 행동 — 보험·고용·외주의 공통 구조 |
| [04. 주인-대리인](./information-asymmetry/04-principal-agent.md) | 정보 비대칭 + 이해 불일치의 정식화 — *incentive-design의 이론적 뿌리*(직결 예고) |
| [05. 실전의 정보 비대칭](./information-asymmetry/05-asymmetry-in-practice.md) | 중고차·보험·채용·B2B 외주 — *어느 쪽이 정보 우위인지* 지도 |
| [06. 플랫폼의 해법](./information-asymmetry/06-platform-solutions.md) | 리뷰·평판·에스크로가 레몬 문제를 푸는 구조 — *신뢰 인프라의 사업화* |

</details>

<br/>

### 🧭 Chapter 6: 시장 실패 II — 외부성과 공공재

> **핵심 질문:** 사적 비용과 사회적 비용이 갈라질 때, 시장은 왜 잘못된 양을 생산하는가?

<details>
<summary><b>외부성, 코즈 정리, 가격 교정, 공공재, 공유지의 비극까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 외부성](./externalities-and-public-goods/01-externalities.md) | 사적 비용 ≠ 사회적 비용 — *과잉 생산·과소 생산*의 기하학 |
| [02. 코즈 정리](./externalities-and-public-goods/02-coase-theorem.md) | 거래비용이 0이면 소유권만으로 해결된다 — *그리고 0이 아니기에 제도가 필요하다* |
| [03. 가격으로 교정](./externalities-and-public-goods/03-pricing-externalities.md) | 피구세·배출권 거래 — 외부성에 *가격표를 붙이는 두 방식* |
| [04. 공공재](./externalities-and-public-goods/04-public-goods.md) | 비배제·비경합과 무임승차 — 시장이 공급하지 못하는 구조, *오픈소스의 역설* |
| [05. 공유지의 비극](./externalities-and-public-goods/05-tragedy-of-commons.md) | 게임 구조와 해법들 — 사유화·규제·*Ostrom의 자치*(gt 집단 게임 예고) |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 내 사업의 시장 구조·정보 비대칭·외부성을 어떻게 진단하고, 정책 뉴스를 어떻게 해독하는가?

<details>
<summary><b>규제의 지도, 미시 진단, 양면시장, 수수료 귀착, 미시로 거짓말하기, 종합까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 규제의 지도](./microeconomics-in-practice/01-map-of-regulation.md) | 시장 실패 유형 → 규제 매핑 — 금융·의료·플랫폼 규제를 *실패 유형으로 분류*(law 직결) |
| [02. 내 사업의 미시 진단](./microeconomics-in-practice/02-micro-diagnosis.md) | 시장 구조·정보 비대칭·외부성 *3축 감사 절차* |
| [03. 양면시장의 미시경제](./microeconomics-in-practice/03-two-sided-markets.md) | 교차 네트워크 외부성 — 한쪽 보조·한쪽 과금의 가격 구조가 정당한 이유(moats 예고) |
| [04. 수수료의 귀착](./microeconomics-in-practice/04-fee-incidence.md) | 플랫폼 수수료 인상은 누가 부담하나 — *탄력성으로 계산하는 실전* |
| [05. 미시로 거짓말하는 법](./microeconomics-in-practice/05-lying-with-micro.md) | 부분균형 체리피킹·"시장에 맡기면"·"규제하면" 만능론 — *방어용* |
| [06. 종합](./microeconomics-in-practice/06-synthesis.md) | 정책 뉴스 1건(가격 규제 또는 보조금)을 *곡선 → 귀착 → 사중손실 → 대안*까지 풀 분석 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "곡선의 정체·귀착·레몬"을 결정에 바로 쓰고 싶다 (2주)</b></summary>

<br/>

**Week 1 — 곡선의 정체와 귀착**
```
Ch1-02  수요곡선의 정체     (WTP 분포의 집계)
Ch1-03  공급곡선의 정체     (한계비용의 집계)
Ch2-01  탄력성의 결정 요인
Ch2-02  세금의 귀착
```

**Week 2 — 시장 실패와 실전**
```
Ch5-01  레몬 시장
Ch5-06  플랫폼의 해법
Ch7-04  수수료의 귀착
Ch7-06  종합              (정책 뉴스 1건을 끝까지 분석)
```

</details>

<details>
<summary><b>🔵 미시경제를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 한계 혁명
Week 2  Chapter 2 전체 — 탄력성과 잉여
Week 3  Chapter 3 전체 — 생산과 비용
Week 4  Chapter 4 전체 — 시장 구조
Week 5  Chapter 5 전체 — 시장 실패 I (정보 비대칭)
Week 6  Chapter 6 전체 — 시장 실패 II (외부성·공공재)
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "내 시장이 어느 구조인가, 규제가 어디 올까"를 진단하려는 창업가 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (시뮬레이션을 손으로 돌리며 진행)

Step 1  Ch4-01  완전경쟁의 중력 — 이윤이 0으로 끌려가는 메커니즘
Step 2  Ch4-05  시장 지배력 — 내 시장의 집중도와 규제 노출
Step 3  Ch5-01  레몬 시장 — 내 시장의 정보 비대칭 진단
Step 4  Ch6-01  외부성 — 내 사업이 만드는 외부 비용/편익
Step 5  Ch7-02  내 사업의 미시 진단 — 3축 감사
Step 6  Ch7-01  규제의 지도 — 다음 규제가 올 자리
Step 7  Ch7-06  종합 — 정책 뉴스를 곡선→귀착→사중손실로 해독

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 모델이 작동/붕괴한 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 — *곡선 기하학*(전부 수치 예제로 재계산 가능) |
| 📜 **사례** | 실제 세계에서 검증된 기록 |
| 🔨 **반례** | *깨지는 조건* — 모델 가정이 무너지는 실제 시장(행동경제학·거래비용의 침입 지점) |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule (*사업 진단·정책 해독의 절차*) |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **곡선은 항상 정체와 함께** 등장합니다. "수요곡선" 단독 사용 금지 — 그것이 *무엇의 집계*인지 매번 상기시킵니다. 그리고 모든 정리에는 가정을 명시합니다(코즈는 거래비용 0, 완전경쟁은 진입 자유). 가정이 무너지는 **🔨 반례**가 이 레포의 심장입니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *모델이 실제로 깨진* 공개 사례를 가져옵니다. 모델은 성공 사례와 같은 비중으로 실패 사례를 함께 봅니다.

| 챕터 | 모델이 깨진 / 경계가 드러난 실제 사례 |
|------|----------------------|
| 1. 한계 혁명 | 행동경제학의 앵커링(WTP가 분포가 아니라 맥락에 좌우) · 베네수엘라 가격 통제와 암시장 |
| 2. 탄력성과 잉여 | 단기 계약·메뉴 비용 때문에 명목대로 귀착되는 구간 · 최저임금 귀착 논쟁 |
| 3. 생산과 비용 | 규모의 불경제(과대 조직) · 한계비용 0 재화에서 무너지는 표준 가격 이론 |
| 4. 시장 구조 | 자연독점에서 정당화되는 독점 · 네트워크 효과로 0이 안 되는 플랫폼 이윤 |
| 5. 정보 비대칭 | 보증이 없어도 작동하는 반복 거래 시장 · 평판 시스템의 조작(가짜 리뷰) |
| 6. 외부성·공공재 | 거래비용이 큰 현실에서 무력한 코즈 정리 · Ostrom의 자치(공유지가 비극이 아닌 사례) |
| 7. 실전 | 부분균형 체리피킹 · "시장에 맡기면"·"규제하면" 만능론의 붕괴 사례 |

---

## 🔬 검증 프로토콜

> 시장 시뮬레이션 + 수치 재계산 + 실제 규제·수수료 사례 매핑. 핵심은 **"곡선이 무엇의 집계인지 코드로 체화하고, 반례로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install numpy` 환경에서 문서 위에서부터 순서대로 실행됩니다.

```python
# 환경: Python 3 + numpy

# 1) 시장 균형 시뮬레이션  ── 이 레포의 척추
#    구매자 100명(WTP 분포)·판매자 100명(한계비용 분포) 매칭
#    → 균형가격 수렴 확인, 잉여 계산
#    → "곡선 = 분포의 집계"를 코드로 체화

# 2) 세금 귀착 실험
#    같은 세금을 수요 탄력/비탄력 두 시장에 부과
#    → 가격 전가율·부담 분할·사중손실 비교
#    → "법적 납부자를 바꿔도 결과 동일" 확인 (귀착의 핵심)

# 3) 레몬 시장 나선 재현
#    품질 균등분포 중고차 시장, 구매자는 평균 품질로만 지불
#    → 고품질 이탈 → 평균 하락 → 재이탈의 나선 시뮬레이션
#    → 보증(신호) 도입 시 시장 복원 확인

# 4) 공유지의 비극 시뮬레이션
#    공동 목초지 + 사적 이익 극대화 에이전트
#    → 고갈 재현 → 쿼터/소유권/벌금 각 제도의 효과 비교

# 5) 수수료 귀착 실측
#    공개된 플랫폼 수수료 변경 사례 1건: 가격·공급자 수 전후 데이터
#    → 탄력성 추정 → 실제 부담 분할 역산

# 6) 규제 매핑 연습
#    한국 규제 10개(전금법·개인정보·중개수수료 상한 등)
#    → 각각 어떤 시장 실패에 대응하는지 분류표 (law 레포의 예습)
```

---

## 🧠 핵심 분석 대상

```
곡선의 정체 (집계의 폭로):
  수요곡선 = 고객들의 WTP를 높은 순으로 줄 세운 것 (pricing의 분포!)
  공급곡선 = 공급자들의 한계비용을 낮은 순으로 줄 세운 것
  균형가격 = 한계 구매자의 WTP ≈ 한계 공급자의 MC가 만나는 곳
  → "가격이 올랐다" = 분포의 어딘가가 움직였다 — 어디인지 물어라

세금의 귀착 (탄력성이 부담을 정한다):
  담배세를 판매자에게 부과 vs 구매자에게 부과 → 결과 동일
  부담 분할 = 탄력성의 역비율: 비탄력적인 쪽(도망 못 가는 쪽)이 더 낸다
  → 응용: 플랫폼 수수료 인상 — 공급자가 비탄력적(대안 없음)이면
    "플랫폼이 부담" 같은 명목과 무관하게 공급자 몫이다
  → 규제 비용·보험료·관세 전부 같은 원리

레몬의 나선 (정보 비대칭이 시장을 죽인다):
  구매자: 품질을 모름 → 평균 품질 가격만 지불
  → 평균보다 좋은 차 주인은 안 팖 → 시장 평균 하락
  → 가격 재하락 → 또 이탈 → ... → 레몬만 남는다
  해법 = 정보 비대칭의 해소 장치:
    보증(판매자가 비용 있는 신호) · 인증(제3자) · 평판(반복 거래)
  → 리뷰 시스템·에스크로·브랜드는 전부 이 나선의 방벽이다

완전경쟁의 중력 (해자의 존재 이유 — moats로 가는 다리):
  초과이윤 발생 → 진입 → 공급 증가 → 가격 하락 → 이윤 0
  → 막는 것이 없는 한 모든 이윤은 0으로 끌려간다
  → 전략의 전부는 이 중력을 막는 구조물(해자) 세우기다
  → strategy-moats는 이 한 장의 그림에서 출발한다

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 비용·세금·수수료의 부담은 명목이 아니라 탄력성으로 판단한다
  Boundary  : 단기에는 계약·메뉴 비용 때문에 명목대로 귀착될 수 있다 —
              귀착의 원리는 가격이 조정될 시간이 지난 뒤의 이야기다
  Rule      : "누가 부담하나"는 질문이 나오면 양측의 대안(탄력성)부터
              적는다. 내 사업에 비용이 부과되면 전가 가능성을 탄력성으로
              추정해 가격 대응을 정하고, 전가 불가면 구조(원가·시장)를 바꾼다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  probabilistic-thinking-distilled → 기댓값 (레몬 시장의 평균 품질 지불)
  pricing-distilled                → WTP 분포 (이 레포에서 시장 전체로 확장된다)

🤝 시너지
  game-theory-distilled            → 과점 = 전략적 상호작용으로 넘어가는 다리
  incentive-design-distilled       → 정보 비대칭 → 주인-대리인의 공통 뿌리

🧬 수렴
  strategy-moats-distilled         → 완전경쟁의 중력이 해자의 존재 이유 (L3 약속)
  law-for-founders-distilled       → 시장 실패 → 규제의 매핑
  markets-investing-distilled      → 균형가격 = 정보 집계의 시장 버전
```

---

## 🙏 Reference

- *The Undercover Economist* — Tim Harford (미시 직관의 실전 번역)
- Akerlof, "The Market for Lemons" (1970) — 역선택 원전
- Coase, "The Problem of Social Cost" (1960) — 코즈 정리 원전
- *Governing the Commons* — Elinor Ostrom (공유지 자치의 실증)
- *Principles of Economics* — N. G. Mankiw 미시 파트 (표준 골격, 비판적으로 사용)
- 공정거래위원회·KDI 공개 보고서 — 한국 시장 구조 데이터

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"수요와 공급을 외우는 것과, 그 곡선이 무엇의 집계인지 알고 시장이 실패하는 곳에서 규제와 기회를 읽는 것은 다르다"**

</div>
