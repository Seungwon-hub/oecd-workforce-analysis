# Global Workforce Modeling for South Korea

데이터사이언스 수업 팀 프로젝트 (Team 4, 5인, 2025.03–2025.06) · 이화여자대학교

World Bank **World Development Indicators(WDI)**의 선진국 17개국·11년(2011–2021) 교육·보건·인구·고용 지표로 고용 구조를 설명하는 회귀 모델을 만들고, 중요 변수를 기준으로 한국과 상위 국가를 비교해 정책 시사점을 도출했습니다.

![feature importance](results/feature_importance.png)

## My Role (김승원)

| 담당 | 내용 | 노트북 |
|---|---|---|
| ML 회귀 모델링 | 팀원별로 시도한 클러스터링·Ridge·Lasso·트리 회귀 중 RandomForest·XGBoost 회귀 담당, XGBoost를 최종 모델로 제안 | `02_modeling_xgboost.ipynb` |
| 분석 흐름 설계 | 피처 중요도 상위 변수 선정 → 한국 vs 상위 10개국 비교 → 해당 국가 정책 조사로 이어지는 분석 방향 정리 | `02_modeling_xgboost.ipynb` |
| Team | 데이터 정리, 국가별 결측치 보간, 상관 히트맵, 정책 리서치, 발표 | `01_preprocessing_eda.ipynb`, `docs/` |

## Pipeline

```
WDI 원본 (19개국 × 2011–2021, 94개 칼럼)
  └─ 01 전처리: 칼럼 정리 → UAE·일본 제외(17개국) → 국가별 결측 보간 → 상관 시각화
       └─ data/wdi_interpolated.csv (187행 × 72칼럼)
            └─ 02 모델링: XGBoost 회귀 → 피처 중요도 → 상위 10개국 vs 한국 비교
```

**결측치 보간 규칙**
- 중간에 빠진 값: 선형 보간
- 연속으로 빠진 값: ffill·bfill로 채운 뒤 2차 다항 보간
- 일부 값은 각국 통계청·OECD 자료에서 직접 찾아 입력

## Target

`T_employers` — **Employers, total (% of total employment)**, WDI `SL.EMP.MPYR.ZS`

취업자 중 고용주(직원을 둔 사업주)의 비율입니다. 발표 당시에는 이를 고용률 지표로 해석했으나, 정확한 정의는 위와 같습니다. 아래 결과와 시사점은 이 정의를 기준으로 읽어 주세요.

## Results

**모델:** `XGBRegressor(n_estimators=300, learning_rate=0.05, max_depth=5)`, 입력 지표 29개, 무작위 80/20 분할

| 지표 | 값 |
|---|---|
| R² | 0.927 |
| RMSE | 0.419 |

**피처 중요도 상위 3개:** 여성 임금근로자 비율(`F_paid_workers`), 전체 임금근로자 비율(`T_paid_workers`), 청년 NEET 비율(`T_youth_NEET`)

**2021년 `T_employers` 상위 10개국과 한국 비교**

| 여성 임금근로자 비율 | 청년 NEET 비율 |
|---|---|
| ![](results/compare_F_paid_workers.png) | ![](results/compare_T_youth_NEET.png) |

- 한국은 임금근로자 비율(여성·전체) 두 지표 모두 비교 국가 중 가장 낮았습니다.
- 청년 NEET 비율은 비교 국가 평균보다 높았습니다.
- 팀은 이를 바탕으로 여성 경력단절 복귀 지원(오스트리아 사례)과 청년 NEET 재참여 프로그램(영국 사례)을 조사해 한국 정책 시사점을 정리했습니다 (`docs/presentation.pdf`).

## Lessons Learned

프로젝트를 마친 뒤 다시 검토하며 정리한 한계입니다.

1. **목표 변수 해석:** `T_employers`는 고용률이 아니라 취업자 중 고용주 비율입니다. 분석 전에 지표 정의부터 확인했어야 했습니다.
2. **정의상 연결된 변수:** 취업자는 임금근로자 아니면 자영업자(고용주 포함)이므로 두 비율의 합은 약 100%입니다. 그래서 `paid_workers`가 중요도 1·2위로 나온 것은 정의상 당연한 관계에 가깝고, 정책 해석의 근거로는 약합니다.
3. **낙관적인 검증 점수:** 국가·연도 행을 무작위로 나눠 같은 나라의 인접 연도가 학습·검증에 함께 들어갔습니다. 아래 한국 실제값 vs 예측값 그래프에서 여러 해가 정확히 겹치는 것도 학습에 쓰인 행이기 때문입니다.

   ![](results/korea_actual_vs_pred.png)

4. **영향 방향:** XGBoost 피처 중요도는 크기만 알려주고 방향(+/−)은 알려주지 않습니다.

**개선 방향:** 고용 형태 구성 변수를 입력에서 제외하고, 국가 단위로 나누는 `GroupKFold`나 최근 연도를 검증에 두는 시간 분할로 다시 평가하며, SHAP으로 변수 영향 방향을 확인합니다.

## Repository Structure

```
oecd-workforce-analysis/
├── notebooks/
│   ├── 01_preprocessing_eda.ipynb   # 전처리·결측 보간·상관 시각화 (팀)
│   └── 02_modeling_xgboost.ipynb    # XGBoost 회귀·피처 중요도·국가 비교 (김승원)
├── data/                            # 데이터 출처와 지표 설명 (data/README.md)
├── results/                         # 결과 그래프
├── docs/presentation.pdf            # 발표 자료 (영문)
└── requirements.txt
```

## How to Run

1. `data/README.md`를 보고 WDI 원본 CSV를 `data/raw/WDI_Indicators_MainData.csv`로 넣습니다.
2. 패키지를 설치합니다.
   ```bash
   pip install -r requirements.txt
   ```
3. `notebooks/`에서 01 → 02 순서로 실행합니다. 01이 `data/wdi_interpolated.csv`를 만들고, 02가 이 파일을 읽습니다. 경로는 각 노트북 맨 위의 `DATA_DIR`만 바꾸면 됩니다.

## Data Source

World Bank, *World Development Indicators* (CC BY 4.0)

## Team

박혜린 · 이은주 · 김승원 · 조승연 · 박지은
