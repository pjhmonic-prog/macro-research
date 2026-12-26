# 01_facts — 주간호 2호 (발행일 2026-12-28 월)

작성: researcher / 작성일: 2026-12-26(토, UTC 기준)
원칙: 사실만 기록. 해석·전망 없음. 숫자마다 값·기준일·출처·링크 표기.

## 수집 방법 관련 주의 (꼭 읽을 것)
- **기준일**: 12/25(금)는 한국·미국 모두 휴장. 국내 시장은 **12/24(목) 마감**, 직전 주 비교는 **12/17(목) 마감**(같은 요일, 일주일 전 영업일). 1호 기준일(12/15) 대비 값도 따로 적었다.
- 미국 금리·유가 원자료(FRED)는 **12/22(화)까지**만 공개되어 있다. FRED에 따르면 다음 갱신은 12/28. Fed 일정표에 따르면 12/24는 연방정부 휴무, 12/25 공휴일이라 H.15(금리) 등 통계 발표가 12/28로 밀렸다. 그래서 미국 금리 원자료 비교는 **12/22 대 12/15**로 했다.
- **원출처 접속**: 이번에는 한국은행 ECOS, FRED, Fed 사이트를 직접 열어 확인했다.
  - ECOS는 로그인·가입 없이 쓸 수 있는 공개 시험용 키("sample", 1회 10건 이내)로 Open API를 불러 값을 읽었다. 링크는 그 조회 주소다.
  - 그 밖의 사이트(언론사·관세청·BEA·BLS 등)는 이 환경에서 직접 열리지 않았다. 해당 값은 **웹 검색 결과 요약 기준(2차)**이다.
- 표의 "확인 수준" 칸: **원출처** = ECOS·FRED·Fed 원자료를 직접 열어 확인 / **2차** = 언론·민간 사이트(검색 요약) 기준 / **2차(단일)** = 2차 출처 1곳뿐.

---

## 0. 1호 채점용 사실

| 항목 | 값 | 기준일 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 원·달러 서울 주간거래 종가(15:30) | **1,335.4원** | 2026-12-24(목) | 원출처 | 한국은행 ECOS 3.1.1.3 원/달러(종가 15:30) | [ECOS 조회](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y003/D/20261214/20261224/0000003) |
| 같은 값(2차 확인 1) | 1,335.4원 (전일비 -3.5원) | 2026-12-24 | 2차 | 뉴시스 「원·달러 환율, 3.5원 내린 1335.4원 마감(종합)」 | [뉴시스](https://mobile.newsis.com/view/NISX20261224_0003923369) · [네이트 게재](https://news.nate.com/view/20261224n22735) |
| 같은 값(2차 확인 2) | 1,335.4원 | 2026-12-24 | 2차 | 파이낸셜뉴스 / 산경투데이 / 자본시장뉴스 | [파이낸셜뉴스](https://www.fnnews.com/news/202612241552219593) · [산경투데이](https://www.sankyungtoday.com/news/articleView.html?idxno=65049) · [자본시장뉴스](https://www.jabon.co.kr/news/articleView.html?idxno=10482) |
| 장중 저가 | 1,333.0원 | 2026-12-24 | 2차(단일) | 산경투데이 등 검색 요약 | [산경투데이](https://www.sankyungtoday.com/news/articleView.html?idxno=65049) |

- 1호 시나리오 경계(1,330원 미만 / 1,330~1,360원 / 1,360원 초과) 중 1,335.4원은 **1,330~1,360원 구간**에 속한다(구간 대조만 기록).
- 참고(종가 아님, 혼동 주의): 하나은행 고시 매매기준율 1,335.70원(잡포스트), 트레이딩뷰 인용 1,333.44원(블록미디어, 측정 시각 다름). [잡포스트](https://www.job-post.co.kr/news/articleView.html?idxno=247611) · [블록미디어](https://www.blockmedia.co.kr/archives/1183559)
- ECOS 일별 종가 흐름(12/14~24): 12/14 1,322.3 · 12/15 1,344.4 · 12/16 1,350.0 · 12/17 1,344.8 · 12/18 1,338.1 · 12/21 1,332.4 · 12/22 1,339.3 · 12/23 1,338.9 · 12/24 1,335.4. (출처: 위 ECOS 조회)

## 0-1. 1호 '단일 출처' 값 재확인

| 1호 항목 | 1호 값 | 원출처 확인 값 | 일치 여부 | 원출처 | 링크 |
|---|---|---|---|---|---|
| 원·달러 종가 12/15 | 1,344.4원 | 1,344.4원 | 일치 | ECOS 원/달러(종가 15:30) | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y003/D/20261214/20261224/0000003) |
| 원·달러 종가 12/8 (직전 주) | 1,320.2원 | 1,320.2원 | 일치 | ECOS | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y003/D/20261207/20261211/0000003) |
| 국고채 3년 12/15 | 3.531% | 3.531% | 일치 | ECOS 1.3.2.1 시장금리(일별) 국고채(3년) | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/817Y002/D/20261214/20261224/010200000) |
| 국고채 10년 12/15 | 약 3.59% (3.588% 계산) | 3.588% | 일치(계산값과 동일) | ECOS 국고채(10년) | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/817Y002/D/20261214/20261224/010210000) |
| 국고채 3년 / 10년 12/14 (1호 참고 사실) | 3.558% / 3.623% | 3.558% / 3.623% | 일치 | ECOS | 위와 같음 |
| 미 국채 2년 12/14 | 4.72% | 4.72% | 일치 | FRED DGS2 | [FRED DGS2](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS2&cosd=2026-12-01&coed=2026-12-31) |
| 미 국채 10년 12/14 | 4.86% | 4.86% | 일치 | FRED DGS10 | [FRED DGS10](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS10&cosd=2026-12-01&coed=2026-12-31) |
| 미 국채 2년 12/15 | 4.670% | 4.67% | 일치 | FRED DGS2 | 위와 같음 |
| 미 국채 10년 12/15 | 4.820% | 4.84% | **불일치(0.02%p)** — 1호는 Investing.com 인용 기사, FRED는 4.84% | FRED DGS10 | 위와 같음 |
| 미 국채 2년 / 10년 12/8 (직전 주) | 4.83% / 5.01% | 4.83% / 5.01% | 일치 | FRED | 위와 같음 |
| 브렌트 12/14 | $84.78 (2월물 선물 정산가) | FRED 브렌트 현물(DCOILBRENTEU) $84.28 | **값 다름 — 지표가 다름**(1호=ICE 선물 정산가, FRED=EIA 유럽 브렌트 현물). 선물 정산가 $84.78은 Newsquawk 헤드라인(“BRENT (G7) SETTLES USD 0.01 HIGHER AT 84.78”)으로 2차 재확인(헤드라인에 날짜 표기 없음, 12/11 정산가 $84.77+$0.01과 맞음) | FRED DCOILBRENTEU / Newsquawk | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILBRENTEU&cosd=2026-12-01&coed=2026-12-31) · [Newsquawk](https://www.newsquawk.com/headlines/crude-wrap-wti-f7-settles-usd-032-higher-at-7752bbl) |
| WTI 12/14 | $77.52 (1월물 선물 정산가) | FRED WTI 현물(DCOILWTICO) $79.19 | **값 다름 — 지표가 다름**(선물 vs 현물). 선물 $77.52는 같은 Newsquawk 헤드라인으로 2차 재확인 | FRED DCOILWTICO / Newsquawk | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILWTICO&cosd=2026-12-01&coed=2026-12-31) · 위와 같음 |
| 브렌트 / WTI 12/15 | $83.17 / $76.08 (선물) | FRED 현물 $83.33 / $77.73 | 지표가 다름(선물 vs 현물) | FRED | 위와 같음 |
| USD/JPY 12/15 | 161.853엔 (연합인포맥스, 서울 마감 무렵) | 161.835엔 | **불일치(0.018엔)** — 측정 시각·출처 차이 | ECOS 3.1.1.2 일본엔/달러 | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y002/D/20261214/20261224/0000002) |
| FOMC 12월 표결 수 (1호 미확인) | 12대 0 / 10대 2 엇갈림 | **12-0** ("for release by a 12-0 vote") | 12대 0으로 확인 | Fed 보도자료(2026-12-09) | [Fed](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm) |

## 0-2. 1호 시나리오 조건 관련 사실

| 날짜 | 항목 | 내용 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 2026-12-18 | 일본은행 금융정책결정회의 | 정책금리(무담보 콜 익일물 목표) 1.25% → **1.50%** (+0.25%p). 표결 7대 2. 1995년 이후 최고 수준으로 보도. 적용일 12/21로 보도 | 2차 | SBS Biz, 머니투데이, 일본은행 결정문(PDF, 직접 열람 못 함) | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353706) · [머니투데이](https://mt.co.kr/world/2026/12/18/2026121813381611711) · [BOJ PDF](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k261218a.pdf) |
| 2026-12-18 이후 | USD/JPY (ECOS) | 12/17 162.21 → 12/18 161.525 → 12/24 161.855 | 원출처 | ECOS 일본엔/달러 | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y002/D/20261214/20261224/0000002) |
| 2026-12-23 | 미 11월 PCE 물가(BEA) | 헤드라인 전월비 +0.1%, 전년비 +3.8%(10월 3.9%로 수정). 근원 전월비 +0.2%, 전년비 +3.4%(10월 3.3%). 명목 소비지출 +0.4%, 실질 +0.3%, 개인소득 +0.3% | 2차 | BEA 보도자료(직접 열람 못 함), Fox Business, StockAnalysis | [BEA](https://bea.gov/news/2026/personal-income-and-outlays-november-2026) · [Fox Business](https://www.foxbusiness.com/economy/november-2026-pce-inflation) · [StockAnalysis](https://stockanalysis.com/news/us-pce-inflation-november-2026/) |
| 2026-12-23 | 미 3분기 GDP 3차 추정(BEA) | 실질 GDP 연율 +4.3%(2차 추정과 같음). 분기 PCE 물가 2.2%, 근원 2.6%(각 0.1%p 상향) | 2차 | BEA 보도자료(직접 열람 못 함) 검색 요약 | [BEA](https://bea.gov/news/2026/gdp-third-estimate-industries-corporate-profits-state-gdp-and-state-personal-income-3rd) · [BEA PDF](https://bea.gov/sites/default/files/2026-12/gdp3q26-3rd.pdf) |
| 2026-12-04~22 | 외국인 코스피 매매 | 13거래일 연속 순매도, 누적 15조 2,047억원 | 2차(단일) | 뉴시스(검색 요약) | [뉴시스](https://mobile.newsis.com/view/NISX20261223_0003921736) |
| 2026-12-15 | 외국인 매매 | 대규모 순매도로 보도(1호 기록) | 2차 | 1호 01_facts 참조 | [KB Think](https://kbthink.com/news-list/view.html?newsId=20261215165011004) |
| 2026-12-23 | 외국인 코스피 매매 | 14거래일 만에 순매수. 유가증권시장 2,442억원(한국거래소 155억원 + 넥스트레이드 2,287억원). 코스피 5,223.44(+0.97%) | 2차 | 뉴시스, 머니투데이 | [뉴시스](https://mobile.newsis.com/view/NISX20261223_0003921736) · [머니투데이](https://www.mt.co.kr/article/2026122315153665628) |
| 2026-12-24 | 외국인 코스피 매매 | 다시 순매도. 금액은 매체별 3,929억원(세계일보) / 약 4,000억원 / 4,067억원(비즈워치). 기관 1조 5,442억원 순매수. 코스피 5,246.43(+0.44%) | 2차(출처 간 상이) | 세계일보, 비즈워치 | [세계일보](https://www.segyebiz.com/newsView/20261224512434) · [비즈워치](https://news.bizwatch.co.kr/article/market/2026/12/24/0032) |
| 2026-12-21 | 관세청 12월 1~20일 수출입 | 아래 4절 참조 | 2차 | — | — |

- 외국인 12/15~24 일별 순매매 합계: 미확인(12/16~22 일별 금액을 개별로 확보하지 못함. 12/4~22 누적만 확보).

---

## 1. 환율

| 항목 | 값 | 기준일 | 직전 주 값 (기준일) | 변화 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|---|---|
| USD/KRW 서울 종가(15:30) | 1,335.4원 | 2026-12-24 | 1,344.8원 (2026-12-17) | -9.4원 | 원출처 | ECOS | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y003/D/20261214/20261224/0000003) |
| USD/KRW 1호 기준일 대비 | 1,335.4원 | 2026-12-24 | 1,344.4원 (2026-12-15) | -9.0원 | 원출처 | ECOS | 위와 같음 |
| USD/KRW 뉴욕 정오 환율(참고, 서울 종가 아님) | 1,341.06원 | 2026-12-18 | 1,325.28원 (2026-12-11) | +15.78원 | 원출처 | FRED DEXKOUS(Fed H.10) | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DEXKOUS&cosd=2026-12-01&coed=2026-12-31) |
| 달러인덱스(DXY) | 106.262 (전일비 -0.071) | 2026-12-24 (측정 시각 기사에 명시 없음) | 106.482 (2026-12-17 서울 마감 무렵) | -0.22 (참고용: 측정 시각 다를 수 있음) | 2차(출처 간 상이) | 산경투데이 / 직전 주: SBS Biz | [산경투데이](https://www.sankyungtoday.com/news/articleView.html?idxno=65049) · [SBS Biz 12/17](https://biz.sbs.co.kr/amp/article/20000353500) |
| DXY 다른 보도(12/24) | 106.05(-0.28%, 콕스뉴스) / 106.35(+0.24%, 이데일리) | 2026-12-24 전후 | — | — | 2차 | 콕스뉴스, 이데일리 | [콕스뉴스](https://www.coxnews.co.kr/news/articleView.html?idxno=7532) · [이데일리](https://marketin.edaily.co.kr/News/ReadE?newsId=02683046645681800) |
| Fed 광의 달러지수(참고, DXY 아님) | 125.8799 | 2026-12-18 | 125.1602 (2026-12-11) | +0.72 | 원출처 | FRED DTWEXBGS | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DTWEXBGS&cosd=2026-12-01&coed=2026-12-31) |
| USD/JPY | 161.855엔 | 2026-12-24 | 162.21엔 (2026-12-17) | -0.355엔 | 원출처 | ECOS 3.1.1.2 일본엔/달러 | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y002/D/20261214/20261224/0000002) |
| USD/JPY 뉴욕 정오(참고) | 161.67엔 | 2026-12-18 | 161.33엔 (2026-12-11) | +0.34엔 | 원출처 | FRED DEXJPUS | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DEXJPUS&cosd=2026-12-01&coed=2026-12-31) |
| USD/CNH (역외 위안) 종가 | 미확인 | 2026-12-24 | 미확인 | 미확인 | — | 종가 수치를 찾지 못함. "6.682위안까지 강세"(장중 수준, 이데일리)만 확인 | [이데일리](https://marketin.edaily.co.kr/News/ReadE?newsId=02683046645681800) |

참고 사실
- 12/23 미·중이 2027-01-10 만료 예정이던 무역 휴전을 6개월(7/10까지) 연장하기로 합의했다고 보도. 12/24 원·달러 하락 관련 보도 내용으로 이 소식과 연말 수출업체 달러 매도가 언급됨. [산경투데이](https://www.sankyungtoday.com/news/articleView.html?idxno=65049) · [utransfer](https://utransfer.com/blog/261224-%ec%98%a4%eb%8a%98%ec%9d%98-%ed%99%98%ec%9c%a8-%ea%b8%80%eb%a1%9c%eb%b2%8c%eb%b9%84%ec%a6%88%eb%8b%88%ec%8a%a4%eb%89%b4%ec%8a%a4/)
- ECOS 원/달러 종가 1주 범위(12/17~24): 고 1,344.8(12/17) / 저 1,332.4(12/21).

## 2. 금리

### 한국 국고채 (ECOS 시장금리 일별, 금융투자협회 최종호가수익률)

| 항목 | 값 | 기준일 | 직전 주 값 (2026-12-17) | 변화 | 1호 기준(12/15) 대비 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|---|---|---|
| 국고채 3년 | 3.456% | 2026-12-24 | 3.510% | -5.4bp | 3.531% → -7.5bp | 원출처 | ECOS 817Y002 국고채(3년) | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/817Y002/D/20261214/20261224/010200000) |
| 국고채 10년 | 3.642% | 2026-12-24 | 3.645% | -0.3bp | 3.588% → +5.4bp | 원출처 | ECOS 817Y002 국고채(10년) | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/817Y002/D/20261214/20261224/010210000) |
| 3·10년 금리차 | 18.6bp | 2026-12-24 | 13.5bp | +5.1bp | 5.7bp → +12.9bp | 원출처 값으로 계산 | 위 두 값 | 위와 같음 |

- ECOS 일별(3년/10년): 12/16 3.475/3.573 · 12/17 3.510/3.645 · 12/18 3.543/3.677 · 12/21 3.528/3.671 · 12/22 3.475/3.651 · 12/23 3.463/3.660 · 12/24 3.456/3.642.

### 미국 국채 (FRED, 미 재무부 고정만기 수익률)

| 항목 | 값 | 기준일 | 직전 주 값 (2026-12-15) | 변화 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|---|---|
| 미 국채 2년 | 4.85% | 2026-12-22 (FRED 최신) | 4.67% | +18bp | 원출처 | FRED DGS2 | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS2&cosd=2026-12-01&coed=2026-12-31) |
| 미 국채 10년 | 5.02% | 2026-12-22 (FRED 최신) | 4.84% | +18bp | 원출처 | FRED DGS10 | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS10&cosd=2026-12-01&coed=2026-12-31) |
| 2·10년 금리차 | 17bp | 2026-12-22 | 17bp | 0bp | 원출처 값으로 계산 | 위 두 값 | 위와 같음 |
| 미 국채 2년 / 10년 12/23 | 미확인 | 2026-12-23 | — | — | — | FRED 미반영(다음 갱신 12/28). 2차 자료는 장중값(10년 5.024%, 2년 4.854%, 09:25 ET)뿐 | [briefs.co](https://www.briefs.co/news/treasury-yields-rise-after-hotter-than-expected-pce-reading/) |
| 미 국채 2년 / 10년 12/24 | 미확인 | 2026-12-24 | — | — | — | 채권시장 14:00 ET 조기 마감. FRED 미반영, 2차 종가도 찾지 못함 | — |

- FRED 일별(2년/10년): 12/16 4.71/4.90 · 12/17 4.81/4.99 · 12/18 4.81/4.98 · 12/21 4.86/5.02 · 12/22 4.85/5.02. FRED 페이지 표기: 최종 갱신 2026-12-23 15:16 CST, 다음 갱신 2026-12-28.

### 정책금리 (현재 수준)

| 항목 | 값 | 기준일 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 한국은행 기준금리 | 3.25% | 2026-11-26 결정 | 2차(1호 기록) | 한국은행 통화정책방향 | [한은](https://www.bok.or.kr/portal/bbs/P0000559/view.do?depth=200690&menuNo=200690&nttId=11067084&programType=newsData&relate=Y) |
| 미 연방기금금리 목표범위 | 4.00~4.25% | 2026-12-09 결정 | 원출처 | Fed 보도자료 ("raise ... by 1/4 percentage point to 4 to 4-1/4 percent", 12-0) | [Fed](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm) |
| 일본은행 정책금리 | 1.50% | 2026-12-18 결정 | 2차 | SBS Biz 등 | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353706) |

## 3. 유가

### 선물 정산가 (2차)

| 항목 | 값 | 기준일 | 직전 주 값 (2026-12-17) | 변화 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|---|---|
| WTI (2월물) | $80.93 (전일비 -$0.36) | 2026-12-24 (조기 마감) | $80.84 (뉴욕 17시 기준가, 공식 정산가 아님) | +$0.09 (참고용) | 2차 / 직전 주 2차(단일) | 검색 요약(DTN·EnergyNow 등) / 직전 주: MeltValue | [DTN](https://www.dtnpf.com/agriculture/web/ag/news/world-policy/article/2026/12/24/oil-ends-christmas-week-lower-amid) · [MeltValue 12/17](https://meltvalue.com/oil-prices-on/2026-12-17.md) |
| 브렌트 (2월물) | $90.80 (+0.2%) | 2026-12-24 | $89.39 (뉴욕 17시 기준가) | +$1.41 (참고용) | 2차 / 직전 주 2차(단일) | Edge Consultancy 등 / 직전 주: MeltValue | [Edge](https://edgeconsultancykw.com/oil-update-24-december-2026/) · [MeltValue 12/17](https://meltvalue.com/oil-prices-on/2026-12-17.md) |
| WTI / 브렌트 12/23 | $81.29 (-$3.05, -3.62%) / $90.65 (-$3.25, -3.46%) | 2026-12-23 | — | — | 2차 | 로이터(GV Wire 게재) | [GV Wire](https://gvwire.com/2026/12/23/oil-prices-settle-3-lower-after-trump-rules-out-immediate-military-action-against-iran/) |
| WTI / 브렌트 12/22 | $84.34 (+3%) / $93.90 (+3.6~3.63%) | 2026-12-22 | — | — | 2차 | 검색 요약, SBS Biz | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000354525) |
| 브렌트 주간(12/18까지) | $90.02 (주간 +6.2%) | 2026-12-18 | — | — | 2차(단일) | Nation Thailand | [링크](https://www.nationthailand.com/news/40074805) |

- WTI 12/24 정산가는 출처 간 $80.93과 $80.85(Investing.com)로 차이. 12/24 정산가는 거래소(CME·ICE) 원자료로 확인 못 함.
- 12/23 하락 관련 보도 내용: 미 대통령의 이란 즉각 군사행동 배제 발언, 달러 강세, 미 원유재고 증가. 12/22 상승 관련 보도 내용: 걸프 유조선 공격 등.

### 현물 (원출처, FRED/EIA)

| 항목 | 값 | 기준일 | 직전 주 값 (2026-12-15) | 변화 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|---|---|
| WTI 현물(쿠싱) | $86.64 | 2026-12-22 (FRED 최신) | $77.73 | +$8.91 | 원출처 | FRED DCOILWTICO | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILWTICO&cosd=2026-12-01&coed=2026-12-31) |
| 브렌트 현물(유럽) | $93.05 | 2026-12-22 (FRED 최신) | $83.33 | +$9.72 | 원출처 | FRED DCOILBRENTEU | [FRED](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILBRENTEU&cosd=2026-12-01&coed=2026-12-31) |

- FRED 현물 일별(WTI/브렌트): 12/16 80.10/85.39 · 12/17 83.67/92.59 · 12/18 83.67/90.39 · 12/21 84.47/92.01 · 12/22 86.64/93.05.
- 현물(FRED)과 선물 정산가는 지표가 달라 값이 다르다. 같은 표 안에서 섞어 비교하지 말 것.

### 두바이유

| 항목 | 값 | 기준일 | 출처 | 비고 |
|---|---|---|---|---|
| 두바이유 (일별·주간) | 미확인 | 2026-12-17~24 | — | 오피넷 원자료 접속 불가, 검색에서 2026년 12월 셋째·넷째 주 수치를 찾지 못함 |

## 4. 한국 수출입

### 2026년 12월 1~20일 (순별 잠정치, 관세청 발표 2026-12-21)

| 항목 | 값 | 전년 동기 대비 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 수출 | 788억 5,800만 달러 (보도상 789억 달러, 같은 기간 역대 최대) | +83.5% | 2차 | 관세청(언론 보도 인용) | [이투데이](https://www.etoday.co.kr/news/view/2663260) · [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353999) · [뉴시스](https://mobile.newsis.com/view/NISX20261221_0003916905) |
| 일평균 수출 | 50억 9,000만 달러 (조업일수 15.5일, 전년보다 1일 적음) | +95.4% | 2차 | 위와 같음 | [뉴시스](https://mobile.newsis.com/view/NISX20261221_0003916905) |
| 반도체 수출 | 392억 7,900만 달러 (비중 49.8%) | +237.3% | 2차 | 위와 같음 | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353999) |
| 무역수지 | +287억 6,000만 달러 (일부 288억) | — | 2차 | 위와 같음 | [이투데이](https://www.etoday.co.kr/news/view/2663276) |
| 수입 | 미확인 | 미확인 | — | 검색 요약에 금액 없음 | — |
| 연초~12/20 누적 수출 | 1조 1,306억 달러 | +65.6% (일부 65.5%) | 2차 | 위와 같음 | [이투데이](https://www.etoday.co.kr/news/view/2663276) |

- 직전 순별(12/1~10, 1호 기록): 수출 377억 달러(+83.4%), 반도체 181억 달러(+243.8%), 무역수지 +111억 달러.
- 관세청 원문 보도자료는 직접 확인하지 못함.

### 2026년 11월 (월간, 산업통상부 2026-12-01 발표) — 1호 기록 그대로
- 수출 1,216.4억 달러(+100.2%), 수입 730.3억 달러(+42.4%), 무역수지 +486.1억 달러, 반도체 629.8억 달러(+264.9%). 출처: [산업통상부](https://www.motir.go.kr/kor/article/ATCL3f49a5a8c/172476/view) (1호 01_facts 4절 참조, 2차 기준)

## 5. 지난주(12/17~24) 주요 사건 (사실만)

| 날짜 | 사건 | 내용 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 12-18 | 일본은행 | 정책금리 1.50%로 인상(7대 2) | 2차 | SBS Biz | [링크](https://biz.sbs.co.kr/amp/article/20000353706) |
| 12-21 | 관세청 | 12월 1~20일 수출 +83.5% | 2차 | 이투데이 | [링크](https://www.etoday.co.kr/news/view/2663260) |
| 12-22 | 국제유가 | 걸프 유조선 공격 보도 뒤 3%대 상승(브렌트 $93.90) | 2차 | SBS Biz | [링크](https://biz.sbs.co.kr/amp/article/20000354525) |
| 12-23 | 미 PCE·GDP | 11월 PCE 전년비 3.8%, 근원 3.4%. 3분기 GDP 3차 4.3% | 2차 | BEA(검색 요약) | [BEA](https://bea.gov/news/2026/personal-income-and-outlays-november-2026) |
| 12-23 | 미·중 | 무역 휴전 6개월 연장 합의(2027-07-10까지) 보도 | 2차 | 산경투데이 등 | [링크](https://www.sankyungtoday.com/news/articleView.html?idxno=65049) |
| 12-23 | 국제유가 | 3%대 하락(브렌트 $90.65, WTI $81.29) | 2차 | 로이터(GV Wire) | [링크](https://gvwire.com/2026/12/23/oil-prices-settle-3-lower-after-trump-rules-out-immediate-military-action-against-iran/) |
| 12-23 | 외국인 | 코스피 14거래일 만에 순매수 | 2차 | 뉴시스 | [링크](https://mobile.newsis.com/view/NISX20261223_0003921736) |
| 12-24 | 서울 외환시장 | 원·달러 1,335.4원(-3.5원) 마감 | 원출처 + 2차 | ECOS, 뉴시스 | [ECOS](https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/731Y003/D/20261214/20261224/0000003) |
| 12-24 | 미국 | 연방정부 휴무, 채권시장 조기 마감. Fed 통계 발표 12/28로 이연 | 원출처(Fed 일정표) | Fed 12월 일정 | [Fed](https://www.federalreserve.gov/newsevents/2026-december.htm) |

## 6. 다음 주 일정 (2026-12-28 월 ~ 2027-01-08 금 전후, 연말연시)

| 날짜(현지) | 국가 | 일정 | 확인 수준 | 출처 | 링크 |
|---|---|---|---|---|---|
| 12-28(월) | 미국 | Fed 통계(H.10 환율, H.15 금리, H.4.1 등) 연휴 이연분 발표. 12/23·24 미 국채 금리가 이때 반영 예정 | 원출처 | Fed 12월 일정 | [Fed](https://www.federalreserve.gov/newsevents/2026-december.htm) |
| 12-29(화) 06:00 KST | 한국 | 12월 기업경기조사·경제심리지수(한국은행) | 2차(1호 기록) | 한국은행 공표일정 | [한은](https://www.bok.or.kr/portal/stats/statsPublictSchdul/listCldr.do?menuNo=200775) |
| 12-30(수) | 한국 | 2026년 증시 마지막 거래일 | 2차 | SBS Biz, 머니투데이방송 | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353397) · [MTN](https://news.mtn.co.kr/article/2026121710063167746) |
| 12-30(수) 14:00 ET | 미국 | **FOMC 의사록(12월 8~9일 회의)** 공개 | 원출처 | Fed 12월 일정 | [Fed](https://www.federalreserve.gov/newsevents/2026-december.htm) |
| 12-31(목) | 한국 | 증시 연말 휴장 | 2차 | SBS Biz | [링크](https://biz.sbs.co.kr/amp/article/20000353397) |
| 12-31(목) | 한국 | 서울 외환시장 휴장 여부 — **미확인** | — | 공식 공지 확인 못 함 | — |
| 01-01(금) | 한국·미국 | 신정 휴장. Fed 통계 1/4로 이연 | 원출처(미국) | Fed 1월 일정 | [Fed](https://www.federalreserve.gov/newsevents/2027-january.htm) |
| 01-01(금) 11:00 KST | 한국 | **2026년 12월 및 연간 수출입 동향**(산업통상 담당 부처) 발표 예정 | 2차(단일, 일정표 사이트) | knowingasset 일정표 | [링크](https://knowingasset.com/app/calendar/16355) |
| 01-04(월) 10:00 KST | 한국 | 2027년 증시 첫 거래일(정규장 10시 개장, 파생 9시 45분) | 2차 | SBS Biz, MTN | [SBS Biz](https://biz.sbs.co.kr/amp/article/20000353397) |
| 1월 첫째 주 | 미국 | ISM 제조업(12월), ADP(12월), ISM 서비스업(12월) — 정확한 날짜 미확인 | 2차 | Newsquawk 1월 일정 | [Newsquawk](https://www.newsquawk.com/headlines/newsquawk-calendar-of-key-events---january-2027) |
| 01-08(금) 08:30 ET | 미국 | **12월 고용상황 보고서(BLS)** | 2차(검색 요약, BLS 페이지 직접 열람 못 함) | BLS 2027 일정 | [BLS](https://www.bls.gov/schedule/2027/) · [BLS 고용 일정](https://www.bls.gov/schedule/news_release/empsit.htm?id=4127) |
| 01-08(금) 15:00 ET | 미국 | 소비자신용(G.19) | 원출처 | Fed 1월 일정 | [Fed](https://www.federalreserve.gov/newsevents/2027-january.htm) |
| 01월 초 | 한국 | 12월 소비자물가동향(국가데이터처) — **날짜 미확인**(통상 월초 3일 전후) | — | 공표일정 확인 못 함 | — |
| 기간 중 없음 | 한국 | **금통위 없음.** 다음 통화정책방향 회의 2027-01-14 | 2차(1호 기록) | SBS Biz, 서울경제 | [SBS Biz](https://biz.sbs.co.kr/article/20000343023) |
| 기간 중 없음 | 미국 | **FOMC 회의 없음.** 다음 회의 2027-01-26~27(잠정) | 원출처 | Fed FOMC 일정 | [Fed](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm) |

- Fed FOMC 일정 페이지의 2027년 회의(모두 잠정): 1/26~27, 3/16~17*, 4/27~28, 6/8~9*, 7/27~28, 9/14~15*, 10/26~27, 11/16~17* (*경제전망 발표). 페이지 요약 기준이며 12월 회의 표기는 요약에 없었음.
- 참고(기간 밖): 미 4분기 GDP 속보 2027-01-28(BEA, 검색 요약). 미 12월 CPI는 1월 셋째 주로 Newsquawk 표기(정확한 날짜 미확인).

---

## 미확인 항목

1. **USD/CNH 12/24 종가와 12/17 값** — 종가 수치를 찾지 못함. 장중 "6.682위안" 보도만 있음.
2. **DXY 12/24 정확한 값** — 출처별 106.05 / 106.262 / 106.35로 다르고 측정 시각이 불분명. 주간 변화(-0.22)는 참고용.
3. **미 국채 2·10년 12/23, 12/24 종가** — FRED·Fed H.15에 아직 미반영(12/28 갱신 예정). 2차 자료는 12/23 장중값뿐.
4. **WTI·브렌트 12/17 공식 정산가** — MeltValue 뉴욕 17시 기준가(단일 출처)만 확보. 12/24 WTI 정산가도 출처 간 $80.93 / $80.85로 차이. 거래소 원자료 미확인.
5. **두바이유(일별·주간)** — 오피넷 접속 불가, 검색으로도 2026년 12월 셋째·넷째 주 수치를 찾지 못함.
6. **12월 1~20일 수입 금액** — 검색 요약에 수입 금액이 없음(무역수지만 확인).
7. **외국인 12/15~24 일별 순매매 합계** — 일별 금액을 다 확보하지 못함. 12/24 순매도 금액은 매체별 3,929억~4,067억원으로 다름.
8. **서울 외환시장 12/31 휴장 여부** — 공식 공지를 확인하지 못함(증시 휴장만 확인).
9. **한국 12월 소비자물가 발표일** — 국가데이터처 공표일정 확인 못 함.
10. **미 ISM 제조업·서비스업, ADP, JOLTS의 1월 정확한 발표일** — 2차 일정표에 주 단위로만 나옴.
11. **1월 1일 12월 수출입 발표 시각(11:00)** — 일정표 사이트 1곳 기준. 부처 공식 공지 미확인.
12. **BEA(PCE·GDP), BLS(고용 일정), 관세청, 일본은행 원문** — 이 환경에서 직접 열리지 않아 검색 요약 기준.
13. **1호 값과 원출처의 차이(기록만)** — 미 국채 10년 12/15: 1호 4.820% vs FRED 4.84%. USD/JPY 12/15: 1호 161.853 vs ECOS 161.835. 브렌트·WTI 12/14는 1호(선물)와 FRED(현물)의 지표가 달라 직접 비교 불가.
