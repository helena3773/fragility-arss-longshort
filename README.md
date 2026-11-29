# 거래 집중도 가중 하방 위험 롱숏 전략

**Fragility × A-RSS — Attention-Weighted Downside-Risk Long/Short in Korean Equities**

> **전략을 두 문장으로** — 하방 위험이 작은 종목을 사고, 하방 위험이 크면서 **사람들이 몰린 날 급등해 온** 종목을 판다. "사람들이 몰린 날"은 그날 거래대금이 그 종목의 지난 1년 가운데 상위권인 날이다.

서강대학교 퀀트금융학회 **QUANTIFI 2026-2 4팀** 프로젝트입니다. 저위험 이상현상과 개인 투자자의 관심 쏠림(attention-driven overpricing)을 결합해, 업종·베타 그룹 안에서 Long/Short을 매칭하는 시장중립형 전략을 설계하고 AUM 1,000억원 기준의 유동성·거래비용 제약 아래에서 검증했습니다.

> **English summary** — A market-neutral long/short strategy for Korean equities. It combines downside risk (Fragility, an LPM1 weighted by trading-attention days) with realized semivariance asymmetry on high-attention days (A-RSS). Positions are matched within industry × beta groups (110% long / 90% short) and sized under ADV-based liquidity limits for a 100bn KRW AUM. Over 2014–2026, net of 40bp round-trip costs and 3% borrow fees, it earned a 22.6% CAGR, a 1.77 Sharpe ratio and a −9.9% max drawdown. The Carhart four-factor alpha is 16.8% per year (t = 6.77).

---

## 핵심 결과

**성과** (신호 2014.03–2026.07, 150개월, 월 리밸런싱, 왕복 40bp·대차 연 3% 차감 후)

| 구분 | CAGR | 연 변동성 | Sharpe | MDD | 월 승률 |
|---|---|---|---|---|---|
| **전 기간** | **22.6%** | 12.0% | **1.77** | **−9.9%** | 73.3% |
| IS 2014–2020 (별도 실행) | 16.3% | 10.8% | 1.46 | −9.9% | 69.0% |
| OOS 2021–2026.08 (별도 실행) | 31.1% | 13.2% | 2.15 | −6.6% | 78.8% |
| KOSPI (2014.04–2026.08) | 10.4% | 23.9% | 0.53 | −34.6% | 56.4% |

**알파** (달력 월, OLS + Newey-West HAC 12, n = 149)

| 모형 | 연 α | t |
|---|---|---|
| Carhart 4팩터 | **16.8%** | **6.77** |
| Carhart 4팩터 + 저변동성(LOWVOL) | 9.4% | 4.21 |

- 저변동성 팩터를 통제해도 연 9.4%의 알파가 남습니다. 알려진 저위험 효과를 재포장한 것이 아니라 **관심 쏠림 과열** 신호의 고유한 몫이 있습니다.
- 13개 연도 모두 연간 수익률이 양(+)이며, KOSPI가 하락한 2018·2022·2024년에도 양(+)입니다.

### 분위수 단조성과 2차원 히트맵

![Quintile & heatmap](assets/quintile_heatmap.png)

결합 점수 분위 수익률이 Q1 +9.1% → Q5 −16.4%로 완전 단조입니다. 하방 위험이 가장 큰 F5 줄에서 A-RSS가 커질수록 수익률이 +3% → −27%로 무너집니다.

### 실제 사례

![Case studies](assets/case_studies.png)

### 36개월 이동 알파·Sharpe (회색: 공매도 전면 금지 기간)

![Rolling alpha](assets/regime_rolling_alpha.png)

---

## 팩터 정의

**거래 집중도 A** — 그날 거래대금이 그 종목의 지난 250영업일 가운데 몇 번째 백분위인가

```math
A_{i,s} = \frac{1}{N}\,\Big|\{\,u \in [s-249,\,s] : TV_{i,u} \le TV_{i,s}\,\}\Big|
```

**① Fragility** — A로 가중한 평균 하락폭 (1차 하방부분적률, LPM1)

```math
Fragility_{i,t} = \frac{\sum_{s} A_{i,s}\,\max(-r_{i,s},\,0)}{\sum_{s} A_{i,s}}
```

**② A-RSS** — A로 가중한 상승·하락 실현 준분산의 비대칭도 (Bollerslev, Li & Zhao 2020의 RSJ에 가중 적용)

```math
\text{A-RSS}_{i,t} = \frac{RS^{+}_{i,t} - RS^{-}_{i,t}}{RS^{+}_{i,t} + RS^{-}_{i,t}}, \qquad RS^{\pm}_{i,t} = \sum_{s} A_{i,s}\, r_{i,s}^{2}\,\mathbb{1}[\pm r_{i,s} > 0]
```

**③ 점수** (월말 유니버스 내 순위, 높을수록 Short)

```math
Score_{i,t} = \text{rank}(Fragility_{i,t}) + 0.33 \times \text{rank}(\text{A-RSS}_{i,t})
```

## 포트폴리오 구성

| 항목 | 규칙 |
|---|---|
| 유니버스 | 보통주, 시가총액 상위 30%, 주가 1,000원 이상, 최근 20영업일 연속 거래, ADV20 20억원 이상 (월평균 448종목) |
| 그룹 매칭 | FnGuide 27업종 × 업종 내 베타 상·하위 2분할. 그룹 안에서 점수 하위 절반 Long, 상위 절반 Short |
| 레그 금액 | Long 110% / Short 90% (Gross 200%, Net +20%) → 사전 베타 평균 −0.03 |
| 체결 | 월말 신호 → 5영업일 분할 체결, 일 주문 ≤ ADV20의 10%, 종목당 상한 2.5% |
| 비용 | 왕복 40bp (50·60·100bp 민감도), 대차 연 3% (5·8·10% 민감도) |
| 편향 통제 | 신호 1일 시차, 상장폐지 종목 포함, IS/OOS 별도 실행 |

## 검증 항목

| 검증 | 내용 |
|---|---|
| 1 | 분위수 단조성, Fragility × A-RSS 2차원 히트맵 |
| 2 | CAPM · FF3 · Carhart 4 · Carhart 4 + LOWVOL 회귀 |
| 3 | 신호 감쇄 (시차별 Rank IC) |
| 4 | 거래비용·대차비용 시나리오, 파라미터 민감도 (14개 대안) |
| 5 | Fama-MacBeth 증분 예측력, 거래 집중도 타이밍 플라시보 (20회) |
| 6–7 | 층별 기여 분해, 스타일 노출 |
| 8 | 시장 과열도 국면별 성과, 36개월 이동 알파 |

자세한 전략 논리, 과적합 통제와 한계, 참고문헌은 [`strategy_file.ipynb`](strategy_file.ipynb)에 정리되어 있습니다.

---

## 데이터

원천 데이터(FnGuide DataGuide)는 라이선스와 용량 때문에 포함하지 않았습니다. 아래 파일을 `data/` 폴더에 두면 노트북을 재현할 수 있습니다 (실행 시간 약 12분).

| 파일 | 내용 |
|---|---|
| `adj_close.csv` | 일별 수정주가 (배당 미반영, 신호용) |
| `div_ac.csv` | 일별 수정주가 (배당 반영, 성과·베타용) |
| `mkt_cap.csv` | 월말 시가총액 |
| `trading_val.csv` | 일별 거래대금 |
| `fn27.csv` | FnGuide 27업종 분류 (시점별) |
| `OLS.csv` | FnGuide SMB·HML·MOM 지수, KOSPI, CD91 |

기간: 2012.01–2026.08, 보통주 3,738종목.

## 실행 방법

```bash
pip install -r requirements.txt
jupyter notebook strategy_file.ipynb
```

## Tech

Python · pandas · NumPy · statsmodels · matplotlib
