## 김예지 · AI Engineer

데이터를 의심하고, 결과로 증명합니다.
모델 성능이 오르지 않을 때 설정보다 **데이터와 예측 결과**를 먼저 확인하고, 지표 하나로 끝내지 않고 **모델이 어디서 왜 틀리는지**까지 분석합니다.

- **Focus**: LLM Evaluation · Computer Vision · NLP
- **Publication**: EACL 2027 Findings 채택 (공동 제1저자, 2026.11) · ACL 2025 (GEM)² Workshop 포스터 발표 (공동 제1저자, 2025.07)

<br>

### Projects

| 프로젝트 | 내용 | 결과 |
|---|---|---|
| **LLM 텍스트 복원 성능 평가 벤치마크**<br>[MLAI-Yonsei/Text-Manipulation](https://github.com/MLAI-Yonsei/Text-Manipulation) | 변형된 텍스트(줄임말·글자 회전 등)를 LLM이 얼마나 복원하는지 평가. 한국어 데이터 구축, 4개 모델(GPT-4o · Claude 3.5 Sonnet · Gemini 1.5 Flash · Qwen1.5-7B) 호출 파이프라인, 정확도 · 편집 거리 · 의미 유사도 채점 코드, 초성·중성·종성 단위 오류 분석 | EACL 2027 Findings 채택 |
| **외국인을 위한 한식 이미지 인식 및 레시피 제공 서비스**<br>[kfood-detection-recipe](https://github.com/ye-jee-hub/kfood-detection-recipe) · [팀 저장소](https://github.com/FnFood/Food_classification) | YOLOv8 객체 탐지. 예측 결과와 라벨을 비교해 라벨 오류를 찾고 Roboflow로 재라벨링(150 → 106종), Flask 서버로 인식 결과와 국문·영문 레시피 연결 | mAP50 0.72 → 0.939 |
| **소셜 미디어 텍스트 우울 경향 분석**<br>[depression-text-analysis](https://github.com/ye-jee-hub/depression-text-analysis) | 정상 · 우울 · 자살 위험 3분류. 데이터셋 구성, EDA(감정별 핵심 단어 · 주제 분석), 직접 만든 테스트 문장 32개로 모델 약점 검증 | 팀 BERT 모델 정확도 98% |
| **사용자 맞춤형 여행지 추천**<br>[travel-recommendation](https://github.com/ye-jee-hub/travel-recommendation) | 국내 여행 데이터 전처리 · EDA, 콘텐츠 기반 필터링 모델(지역 편중 완화 샘플링, 인기도 보정, 여행 스타일 TF-IDF) | — |

<br>

### Tech Stack

- **Language**: Python, SQL
- **ML / DL**: YOLOv8 (Ultralytics), Hugging Face Transformers, Sentence-BERT, scikit-learn, TensorFlow/Keras
- **LLM**: OpenAI · Anthropic · Gemini API (Batch API 포함)
- **Data**: Pandas, NumPy, Matplotlib, Roboflow
- **Web**: Flask

<br>

### Education

- 제로베이스 MLAI 연구 과정 수료 (연세대학교 MLAI 연구실 논문반) · 2024.11 – 2025.04
- 제로베이스 데이터분석 취업스쿨 수료 · 2024.04 – 2024.10
- 명지전문대학교 컴퓨터공학 전공 졸업 · 2024.02
- ADsP, SQLD
