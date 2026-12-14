1. 프로젝트 정보

전기차 보급률과 전기차 보조금간 관계 분석 : 시도별 전기차 보조금이 전기차 보급에 미치는 영향

2. 데이터 정보

데이터 파일명: panel.csv
관측 개체: 시도
분석 기간: 2021~2025년
관측 주기: 1년
개체 수: 17
시점 수: 5
총 관측 개수: 85

3. 변수 

연료비차이: 휘발유 가격 - 2.47 전력요금 (원)
면제여부: 채권 구매의무 면제 관련 지표, 1=면제 (0·1)
전기차순증가: 시도별 연간 전기차 등록 순증가 대수 (대)
전년도전체자동차: 시도별 전년도 전체 자동차 등록 대수 (대)
전기차지원대수: 전기차 보조금 지원 공고 물량 (대)
전기차보조금: 국고·지방비를 합친 구매보조금의 공고 대수 가중평균 (만원)
최고기온: 시도·연도별 최고기온 (°C)
최저기온: 시도·연도별 최저기온 (°C)
강수량: 월합산강수량의 연평균 (mm)
평균연령: 시도별 평균연령 (세)
가계소득: 시도별 가계총처분가능소득 (만원)
도시화율_용도: 용도지역 기준 도시화율 (%)
충전기수: 시도별 전년도 누적 전기차 충전기 수 (기)

4. 데이터 출처 #"자료명: 기관명 (URL 또는 출처 경로)" 형식으로 모든 데이터 출처를 기재하시오(자료 한 개당 한 줄)

연료비차이: 한국석유공사 오피넷, 「[지역별 평균판매가격](https://www.opinet.co.kr/user/dopospdrg/dopOsPdrgAreaView.do)」. , 공공데이터포털 한국전력공사 전기차 충전 전력 판매 실적 https://www.data.go.kr/data/15120784/fileData.do.
면제여부: 행정안전부 자치법규정보시스템, 「[시도별 지역개발기금·도시철도채권 관련 조례 검색](https://www.elis.go.kr/)」.
전기차순증가: 무공해차 통합누리집, 「[데이터·통계 — 무공해차 보급 및 충전 인프라](https://www.ev.or.kr/nportal/stats/statsDashboard.do)」.
전년도전체자동차: 국토교통부, 「[자동차등록현황보고](https://stat.molit.go.kr/portal/cate/statAnalsView.do?hRsId=58)」.
전기차보조금: 각 지방자치단체, 「[전기자동차 보급사업 공고 — 무공해차 통합누리집 공고·지급현황](https://www.ev.or.kr/nportal/buySupprt/initSubsidyPaymentMotorCheckAction.do)」.
전기차지원대수: 각 지방자치단체, 「[전기자동차 보급사업 공고 — 무공해차 통합누리집 공고·지급현황](https://www.ev.or.kr/nportal/buySupprt/initSubsidyPaymentMotorCheckAction.do)」.
최고기온: 기상청, 「[기상자료개방포털 종관기상관측(ASOS)](https://data.kma.go.kr/data/grnd/selectAsosRltmList.do)」.
최저기온: 기상청, 「[기상자료개방포털 종관기상관측(ASOS)](https://data.kma.go.kr/data/grnd/selectAsosRltmList.do)」.
강수량: 기상청, 「[기상자료개방포털 종관기상관측(ASOS)](https://data.kma.go.kr/data/grnd/selectAsosRltmList.do)」.
평균연령: 행정안전부, 「[지역별 주민등록 인구 평균연령](https://www.data.go.kr/data/3033255/fileData.do)」.
가계소득: 국가데이터처, 「[2024년 지역소득(잠정)](https://mods.go.kr/boardDownload.es?bid=243&list_no=442567&seq=1)」.
도시화율_용도: 토지이음, 「[도시계획통계](https://www.eum.go.kr/web/cp/st/stUpisStatDet.jsp)」.
충전기수: 한국환경공단, 공공데이터포털을 통해 자료를 요청하여 내부자료를 받아 사용.

5. 공개 제한 변수 

충전기수 : 공개된 데이터가 아닌 한국환경공단 내부자료를 요청하여 제공받아 사용하여 panel.csv 에서 제외한 후 제출하였음 

6. 결과 재현 코드

코드 파일명: Code.ipynb
필요한 패키지: numpy, pandas, matplotlib, scipy, seaborn, statsmodels, ipython, jupyter

7. 생성형 AI 활용

사용 도구: 
장경호 Claude, ChatGPT, Gemini
강호성 Claude, ChatGPT
김지윤 Claude, ChatGPT
이동명 Claude
이한울 ChatGPT 

AI 활용 비율 : 80%

주요 활용 내용: 
장경호 회귀분석 코드작성, 데이터 검색 및 출처 확인, 회귀분석 결과 정리 및 도표화
강호성 통계량, 상관관계, VIF 코드작성, 통계량 특이사항 원인 조사
김지윤 데이터 수집 및 출처 정리, 발표자료 검토
이동영 선행연구 가설 근거 정리, 분석 결과와 데이터 해석
이한울 데이터 분석 코드작성

 
