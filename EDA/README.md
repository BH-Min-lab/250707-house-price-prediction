# EDA (Exploratory Data Analysis)

서울시 아파트 가격 예측을 위한 탐색적 데이터 분석 및 피처 엔지니어링 노트북입니다.

## 노트북 목록

### 1. 01_data_preprocess.ipynb
**데이터 전처리 파이프라인**
- 결측치 처리 (아파트명, 연속형/범주형 분리)
- 시군구 파싱 → 구/동 분리
- 계약년월일 생성 및 파싱
- 외부 데이터 병합 (COFIX 금리, 주택공급량)
- 신축여부 파생변수 생성 (10년 미만)
- 동별 평균 가격 인코딩
- Label Encoding (아파트명, 구)

### 2. 02_feature_engineering_subway.ipynb
**역세권 피처 엔지니어링**
- Haversine 거리 계산으로 최근접 지하철역 거리 산출
- `min_subway_dist` 피처 생성
- 역세권 구분 (0.8km 이내: 역세권, 1.2km 이내: 중간, 그 외: 비역세권)

### 3. 03_model_comparison_optuna.ipynb
**모델 비교 및 하이퍼파라미터 튜닝**
- XGBoost, LightGBM, CatBoost, RandomForest 비교
- Optuna를 활용한 하이퍼파라미터 최적화
- 모델별 RMSE 성능 비교:
  - XGBoost: 6,219 RMSE
  - LightGBM: 5,944 RMSE
  - CatBoost: 7,294 RMSE
  - RandomForest: 7,279 RMSE

## 주요 인사이트

1. **Target 분포**: 우측 치우침(right-skewed) → `np.log1p()` 변환 적용
2. **시간 피처**: 2020년 이후 시장 변화가 크게 작용
3. **위치 피처**: 역세권 여부가 가격에 유의미한 영향
4. **외부 데이터**: COFIX 금리, 주택공급량이 예측력 향상에 기여
