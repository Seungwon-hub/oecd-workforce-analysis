# Data

## 출처

World Bank, *World Development Indicators (WDI)* — CC BY 4.0
수업 당시에는 Kaggle에 올라온 WDI 추출본(`WDI_Indicators_MainData.csv`)을 사용했습니다.

- 국가: 선진국 19개국 → 결측이 많은 UAE·일본을 빼고 **17개국**
  (AUS, AUT, BEL, CAN, DNK, FIN, FRA, DEU, ITA, KOR, NLD, NOR, ESP, SWE, CHE, GBR, USA)
- 기간: 2011–2021 (11년)
- 최종 데이터: 187행(17개국 × 11년) × 72칼럼

## 원본 데이터 받는 법

원본 CSV는 저장소에 포함하지 않았습니다. 아래 둘 중 한 가지로 준비해 `data/raw/WDI_Indicators_MainData.csv`로 저장하세요.

1. 수업 때 받은 `WDI_Indicators_MainData.csv` 파일을 그대로 넣기
2. [World Bank DataBank](https://databank.worldbank.org/source/world-development-indicators)에서 위 17개국(+UAE·일본), 2011–2021년, 아래 지표 코드를 선택해 CSV로 내려받기
   - 01 노트북은 칼럼 이름 끝의 `[지표코드]`를 읽어 변수명을 바꾸므로, DataBank에서 받은 파일이면 칼럼 순서만 맞추면 됩니다.

## 폴더 구조

```
data/
├── raw/
│   └── WDI_Indicators_MainData.csv   # 원본 (직접 넣기)
└── wdi_interpolated.csv              # 01 노트북 실행 시 생성, 02 노트북 입력
```

## 변수 목록

이름 앞의 `F_` / `M_` / `T_`는 여성 / 남성 / 전체입니다. 02 노트북의 목표 변수는 `T_employers`(취업자 중 고용주 비율)입니다.

### 교육·연구 (12개)

| 변수명 | WDI 지표 코드 |
|---|---|
| `T_public_edu_exp` | `SE.XPD.CTOT.ZS` |
| `F_bachelor_25p` | `SE.TER.CUAT.BA.FE.ZS` |
| `M_bachelor_25p` | `SE.TER.CUAT.BA.MA.ZS` |
| `T_bachelor_25p` | `SE.TER.CUAT.BA.ZS` |
| `F_master_25p` | `SE.TER.CUAT.MS.FE.ZS` |
| `M_master_25p` | `SE.TER.CUAT.MS.MA.ZS` |
| `T_master_25p` | `SE.TER.CUAT.MS.ZS` |
| `F_doctoral_25p` | `SE.TER.CUAT.DO.FE.ZS` |
| `M_doctoral_25p` | `SE.TER.CUAT.DO.MA.ZS` |
| `T_doctoral_25p` | `SE.TER.CUAT.DO.ZS` |
| `RD_expenditure` | `GB.XPD.RSDV.GD.ZS` |
| `sci_tech_journals` | `IP.JRN.ARTC.SC` |

### 보건 (5개)

| 변수명 | WDI 지표 코드 |
|---|---|
| `health_exp` | `SH.XPD.CHEX.GD.ZS` |
| `gov_health_exp` | `SH.XPD.GHED.GD.ZS` |
| `hospital_beds` | `SH.MED.BEDS.ZS` |
| `nurse_midwife_per_1K` | `SH.MED.NUMW.P3` |
| `physicians_per_1K` | `SH.MED.PHYS.ZS` |

### 인구 (6개)

| 변수명 | WDI 지표 코드 |
|---|---|
| `annual_population_growth` | `SP.POP.GROW` |
| `F_population` | `SP.POP.TOTL.FE.IN` |
| `M_population` | `SP.POP.TOTL.MA.IN` |
| `T_population` | `SP.POP.TOTL` |
| `F_survival_to_65` | `SP.DYN.TO65.FE.ZS` |
| `M_survival_to_65` | `SP.DYN.TO65.MA.ZS` |

### 고용 (47개)

| 변수명 | WDI 지표 코드 |
|---|---|
| `F_employers` | `SL.EMP.MPYR.FE.ZS` |
| `M_employers` | `SL.EMP.MPYR.MA.ZS` |
| `T_employers` | `SL.EMP.MPYR.ZS` |
| `T_agriculture_emp` | `SL.AGR.EMPL.ZS` |
| `F_agriculture_emp` | `SL.AGR.EMPL.FE.ZS` |
| `M_agriculture_emp` | `SL.AGR.EMPL.MA.ZS` |
| `T_industry_emp` | `SL.IND.EMPL.ZS` |
| `F_industry_emp` | `SL.IND.EMPL.FE.ZS` |
| `M_industry_emp` | `SL.IND.EMPL.MA.ZS` |
| `T_service_emp` | `SL.SRV.EMPL.ZS` |
| `F_service_emp` | `SL.SRV.EMPL.FE.ZS` |
| `M_service_emp` | `SL.SRV.EMPL.MA.ZS` |
| `F_emp_ratio_15P` | `SL.EMP.TOTL.SP.FE.ZS` |
| `M_emp_ratio_15P` | `SL.EMP.TOTL.SP.MA.ZS` |
| `T_emp_ratio_15P` | `SL.EMP.TOTL.SP.ZS` |
| `F_emp_ratio_15_24` | `SL.EMP.1524.SP.FE.ZS` |
| `M_emp_ratio_15_24` | `SL.EMP.1524.SP.MA.ZS` |
| `T_emp_ratio_15_24` | `SL.EMP.1524.SP.ZS` |
| `F_PT_emp` | `SL.TLF.PART.FE.ZS` |
| `M_PT_emp` | `SL.TLF.PART.MA.ZS` |
| `T_PT_emp` | `SL.TLF.PART.ZS` |
| `F_self_employed` | `SL.EMP.SELF.FE.ZS` |
| `M_self_employed` | `SL.EMP.SELF.MA.ZS` |
| `T_self_employed` | `SL.EMP.SELF.ZS` |
| `F_youth_NEET` | `SL.UEM.NEET.FE.ME.ZS` |
| `M_youth_NEET` | `SL.UEM.NEET.MA.ME.ZS` |
| `T_youth_NEET` | `SL.UEM.NEET.ME.ZS` |
| `F_adv_edu_unemp` | `SL.UEM.ADVN.FE.ZS` |
| `M_adv_edu_unemp` | `SL.UEM.ADVN.MA.ZS` |
| `T_basic_edu_unemp` | `SL.UEM.BASC.ZS` |
| `F_basic_edu_unemp` | `SL.UEM.BASC.FE.ZS` |
| `M_basic_edu_unemp` | `SL.UEM.BASC.MA.ZS` |
| `T_int_edu_unemp` | `SL.UEM.INTM.ZS` |
| `F_int_edu_unemp` | `SL.UEM.INTM.FE.ZS` |
| `M_int_edu_unemp` | `SL.UEM.INTM.MA.ZS` |
| `F_unemp` | `SL.UEM.TOTL.FE.ZS` |
| `M_unemp` | `SL.UEM.TOTL.MA.ZS` |
| `T_unemp` | `SL.UEM.TOTL.ZS` |
| `F_youth_Unemp` | `SL.UEM.1524.FE.ZS` |
| `M_youth_Unemp` | `SL.UEM.1524.MA.ZS` |
| `T_youth_Unemp` | `SL.UEM.1524.ZS` |
| `F_vuln_emp` | `SL.EMP.VULN.FE.ZS` |
| `M_vuln_emp` | `SL.EMP.VULN.MA.ZS` |
| `T_vuln_emp` | `SL.EMP.VULN.ZS` |
| `F_paid_workers` | `SL.EMP.WORK.FE.ZS` |
| `M_paid_workers` | `SL.EMP.WORK.MA.ZS` |
| `T_paid_workers` | `SL.EMP.WORK.ZS` |
