이 쪽은 API, 모델, Dashboard, Simulator 사이의 경계와 요청이 지나가는 길을 설명합니다. 배포 흐름은 [[배포와 CI CD]]에 있습니다.

![구성도](https://raw.githubusercontent.com/youneedpython/melting-tank-mlops/main/docs/assets/system_overview.png)

| 층 | 구성 | 맡은 일 |
|---|---|---|
| 입력 | `mes_simulator.py` | Sample CSV를 10행씩 끊어 주기적으로 예측 API 호출 |
| API | `app/main.py`, `app/schemas.py` | API Key 확인, 10개 시점 검사, 응답 형식 |
| 추론 | `app/inference.py`, `app/utils.py` | 값 선택, 정규화, 모델 실행, OK / NG 판정 |
| 기록 | `app/storage.py` | 최근 예측 30건을 메모리에 보관 |
| 화면 | `app/dashboard.py` | 지표 계산(`/dashboard/data`)과 Dashboard 화면 |
| 알림 | `app/utils.py` | NG일 때 Slack Webhook 전송 |

### 설계에서 정한 것

**모델과 Scaler는 서버가 시작할 때 한 번만 읽습니다.** 요청마다 읽으면 응답이 느려지기 때문입니다. 읽지 못하면 서버가 시작되지 않게 해서, 모델 파일이 빠진 Image가 배포되면 바로 드러나게 했습니다.

**모델 출력을 불량 확률로 바꿔서 씁니다.** 학습 Notebook이 `LabelEncoder`로 Label을 만들어 `NG = 0`, `OK = 1`이 되었고, 모델 출력은 정상일 확률입니다. 서비스는 `1 - 모델 출력`을 불량 확률로 씁니다. 처음에는 이 변환이 없어 판정이 반대였습니다([[문제 해결 기록]] 8번).

**Dashboard는 Browser에서 그립니다.** 서버는 지표와 그래프 데이터만 JSON으로 주고, Browser의 Plotly.js가 그립니다. 서버에서 그래프 HTML을 만들던 방식은 Health Check를 막아 `503`을 일으켰습니다([[문제 해결 기록]] 4번).

**입력 검사는 두 번 합니다.** 요청 형식 단계(`schemas.py`)에서 10개 시점인지 먼저 확인해 모델을 실행하기 전에 거절하고, 추론 함수에서도 한 번 더 확인합니다.

## 요청이 지나가는 길

1. Simulator가 `x-api-key` Header와 함께 `POST /predict`로 센서 값 10개 시점을 보냅니다.
2. API가 Key와 개수를 확인합니다. Key가 틀리면 `401`을 돌려주고, 개수가 틀리면 모델을 실행하지 않고 거절합니다.
3. `MELT_TEMP`, `MOTORSPEED` 2개 값을 골라 MinMaxScaler로 정규화하고 `(1, 10, 2)` 모양으로 바꿉니다.
4. LSTM 모델이 정상일 확률을 계산하고, 서비스가 불량 확률로 바꿉니다.
5. 불량 확률이 Threshold 이상이면 NG로 판정하고, 결과를 메모리에 기록합니다.
6. NG이면 응답을 보낸 뒤 Background Task로 Slack 알림을 보냅니다.
7. Dashboard는 주기적으로 `GET /dashboard/data`를 불러 그래프와 KPI 카드를 갱신합니다.

## 환경

| 환경 | 주소 또는 구성 | 상태 |
|---|---|---|
| Local | `http://localhost:8000` | 2026-10-06 실행 확인 |
| AWS | ECS Fargate (`ap-northeast-2`), ALB | 지금 실행 중인지 확인하지 않음 |
