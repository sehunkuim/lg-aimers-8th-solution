# LG Aimers 8th - Team 미쿠짱 Final Solution

![Cover](assets/cover.jpg)

LG Aimers 8기 LLM 경량화 오프라인 해커톤 최종 솔루션 저장소입니다.

## Result
- Contest: LG Aimers 8th (LLM Lightweighting Hackathon)
- Team: 미쿠짱
- Placement: 2nd place

## What This Repo Contains
- `solution_sota.ipynb`: 핵심 실험/추론/제출 노트북
- `8th_Aimers_미쿠짱.pdf`: 최종 발표 자료
- `requirements.txt`: 재현용 Python 패키지 목록
- `environments.txt`: 실행 환경 정보

## Method Snapshot
- Quantization 중심의 경량화 실험 (W8A8, W4A16, FP8 계열)
- Calibration 데이터 구성 및 seed 변화에 따른 오차 민감도 분석
- 추가 실험: pruning + quantization 조합 검증
- 벤치마크 기반 성능/효율성 비교 후 제출

## Reproduce (Quick Start)
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook solution_sota.ipynb
```

## Competition and References
- LG AI Research news: https://www.lgresearch.ai/news/view?seq=638
- DACON competition page: https://dacon.io/competitions/official/236673/overview/description

## Notes
- 일부 데이터/모델 가중치는 라이선스 및 대회 정책에 따라 본 저장소에 포함되지 않을 수 있습니다.
- 실험 파이프라인은 발표 자료와 노트북을 기준으로 확인할 수 있습니다.
