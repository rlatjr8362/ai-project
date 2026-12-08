# 서울시 카페 입지 분석

서울에서 새로 카페를 연다면 어디부터 살펴봐야 할까요? 서울시 상권분석서비스 데이터를 바탕으로 **25개 자치구의 카페 매출을 설명하는 회귀모델**을 만들고, **420개 행정동에서 입지 후보 3곳**을 골랐습니다.

김석호 · 엘리스 ABA 1차 프로젝트 · Python, pandas, Jupyter, scikit-learn, statsmodels

[최종 보고서](reports/최종_인사이트_리포트.md) · [발표 자료](reports/발표자료/김석호%20ABA2%201차%20발표.pdf) · [최종 후보 데이터](data/processed/서울_최종후보_3곳_v2.csv)

## 분석 결과

자치구 단위에서는 **직장인구의 로그값, 가구 수, 집객시설 수**가 카페 1곳당 평균 추정매출을 설명하는 변수로 선택됐습니다. 선형회귀의 전체 학습 R²는 **0.85**, 한 구씩 빼고 검증한 LOOCV R²는 **0.78**입니다. 같은 변수로 학습한 랜덤포레스트의 LOOCV R²는 **0.41**이었습니다.

행정동은 전체 점포 수가 20개 이상인 곳을 대상으로, 점포당 매출 상위 지역에서 역성장 지역을 제외한 뒤 시간대별 매출 균형까지 비교했습니다.

| 후보 | 선정 근거 |
| --- | --- |
| **소공동** | 카페 1곳당 평균 추정매출 1위 |
| **잠실2동** | 최종 후보군 최고 성장률 **25.6%** |
| **서초4동** | 아침·점심·저녁 매출 균형 **94.0점**. 점포가 40개 이상인 후보 중 1위 |

![서울시 카페 입지 분석에서 선정한 최종 후보 행정동](reports/figures/그림3_최종후보_행정동.png)

## 분석 순서

| 단계 | 확인할 내용 | 자료 |
| --- | --- | --- |
| 1. 탐색 | 매출 분포, 결측치·이상치, 상권 변화 지표 | [EDA 노트북](notebooks/1.0-eda.ipynb) · [탐색 보고서](reports/EDA_리포트.md) |
| 2. 모델링 | 기준선·선형회귀·랜덤포레스트 비교, LOOCV, 잔차와 선택편향 점검 | [모델링 노트북](notebooks/2.0-modeling.ipynb) · [모델링 보고서](reports/모델링결과보고서.md) |
| 3. 후보 선정 | 점포 수와 성장률 필터, 시간대 균형점수, 민감도 분석 | [인사이트 노트북](notebooks/3.0-insights.ipynb) · [최종 보고서](reports/최종_인사이트_리포트.md) |

## 로컬에서 다시 실행하기

Windows PowerShell에서 Python 3.13 환경을 만든 뒤 Jupyter를 실행합니다.

```powershell
git clone https://github.com/rlatjr8362/ai-project.git
cd ai-project
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

1. 각 노트북의 설정 셀에서 `프로젝트_루트`를 복제한 `ai-project` 폴더의 절대 경로로 바꿉니다.
2. 위 표의 1 → 2 → 3 순서로 노트북을 실행합니다. 모델링 노트북이 생성하는 `data/processed/서울_자치구_모델링결과.csv`를 인사이트 노트북이 읽습니다.
3. 분석에 쓰는 가공 CSV는 [data/processed](data/processed/), 원본 CSV와 ZIP은 [data/raw](data/raw/)에 있습니다. [컬럼 설명서](references/data_dictionary.md)

## 데이터와 해석 범위

- 분석 기간은 자치구 **2021년 1분기–2026년 1분기**, 행정동 **2025년 4분기까지**입니다. 행정동의 점포당 매출은 일반점포와 프랜차이즈 점포를 합한 수로 나눴습니다.
- 자치구 회귀는 25개 표본에서 관찰된 관계를 설명합니다. 입지 후보는 추정매출 중심이며, 순이익을 판단하려면 임대료·권리금·경쟁 밀도도 필요합니다. [해석과 한계](reports/최종_인사이트_리포트.md)
- 데이터 출처는 서울특별시의 상권분석서비스이며, 공공누리 제1유형(출처 표시) 조건을 따릅니다. [자치구 추정매출](https://data.seoul.go.kr/bsp/wgs/dataView/data300View/5979.do) · [행정동 추정매출](https://data.seoul.go.kr/dataList/OA-22175/S/1/datasetView.do)

## 다른 분석 기록

[금융 데이터](금융데이터분석.ipynb) · [엔터테인먼트 데이터](엔터데이터분석.ipynb) · [유통 데이터 1](유통데이터분석.ipynb) · [유통 데이터 2](유통데이터분석2.ipynb)
