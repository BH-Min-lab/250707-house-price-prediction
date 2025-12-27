# Modeling

서울시 아파트 가격 예측 최종 모델 노트북입니다.

## 노트북 목록

### 1. experiment_016.ipynb (Best Model)
**Surrogate 모델 기반 잔차 보정**

- **Main Model**: LightGBM (n_estimators=3000)
- **Surrogate Model**: RandomForest (잔차 예측)
- **핵심 아이디어**: 메인 모델이 잘 예측하지 못하는 영역(특히 2020년 이후)을 Surrogate 모델로 보정

**성능**:
| 단계 | Validation RMSE |
|------|-----------------|
| Main Only | 5,913 |
| + Surrogate | 4,999 |

### 2. ensemble_team.ipynb
**팀 통합 앙상블 모델**

- 여러 팀원의 모델을 통합한 앙상블 버전
- 다양한 피처 버전 실험 결과 포함

## 최종 결과

| 모델 | Public RMSE | Private RMSE |
|------|-------------|--------------|
| Ensemble (v3) | 17,989 | 11,747 |
| Surrogate (v8) | 14,489 | **13,091** |
| LightGBM (v8) | 16,194 | 11,534 |

**최종 순위: 1위** (Private RMSE: 13,091)
