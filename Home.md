**용해탱크 공정의 센서 값으로 불량 가능성을 예측하고, 그 추이를 Dashboard로 보여 주는 서비스입니다.** README가 무엇을 제공하는지 요약한다면, 이 Wiki는 어떻게 동작하고 왜 그렇게 구성했는지를 설명합니다.

## 한눈에 보기

| | |
|---|---|
| 서비스 | 센서 값 10개 시점 → 불량 확률과 OK / NG 판정, 예측 추이 Dashboard |
| 모델 | LSTM (온도 · 교반 속도 2개 값), 학습은 [melting-tank-lstm-baseline](https://github.com/youneedpython/melting-tank-lstm-baseline) |
| 실행 | FastAPI + MES Simulator |
| 배포 | AWS ECS Fargate, CodeBuild, CodePipeline |

## 이 프로젝트에서 보여 주려는 것

1. 학습한 모델을 API로 감싸고 AWS에 자동 배포하기까지의 과정 → [[Architecture]] · [[배포와 CI CD]]
2. 배포하면서 만난 문제를 어떻게 찾고 고쳤는가 → [[문제 해결 기록]]
3. 하지 않은 것과 남은 한계 → [[Roadmap과 한계]]

## 숫자로 본 진행

| 항목 | 값 | 근거 |
|---|---|---|
| 개발 기간 | 2025-11-12 ~ 2025-11-25 | Commit 기록 |
| Commit | 27개 (문서 정리 전) | `git log` |
| 모델 Parameter | 10,651개 | `model/best_model.keras` |
| Sample 데이터 | 100행 (OK 60, NG 40) | `data/mes_sample_data.csv` |
| 자동 Test | 0개 | 저장소에 Test 없음 |

## 문서 안내

| 쪽 | 내용 |
|---|---|
| [[Architecture]] | 구성 요소, 설계에서 정한 것, 요청이 지나가는 길 |
| [[배포와 CI CD]] | CodeBuild, CodePipeline, ECS Fargate 배포 흐름 |
| [[문제 해결 기록]] | 배포와 Dashboard에서 만난 문제 8건 |
| [[주요 결정]] | 고른 것과 고르지 않은 것, 바꾼 결정 |
| [[Local 실행]] | Local에서 API와 Simulator 실행 |
| [[Roadmap과 한계]] | 하지 않은 것, 알려진 한계 |
