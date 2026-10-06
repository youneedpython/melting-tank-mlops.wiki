이 쪽은 Local에서 API 서버와 Simulator를 실행하는 순서를 정리합니다. 2026-10-06에 Windows 10, Python 3.11에서 아래 순서로 실행해 확인했습니다.

## 준비

- Python `3.10` 또는 `3.11` (Docker Image는 `3.10`)
- TensorFlow를 설치할 여유 공간

## 1. 설치

```bash
python -m venv venv
source venv/Scripts/activate              # Windows Git Bash (macOS / Linux는 venv/bin/activate)
pip install -r requirements.txt
```

## 2. API 서버

```bash
API_KEY=my-local-key uvicorn app.main:app --port 8000
```

`http://localhost:8000/readyz`가 `{"ready": true, "version": "1.0.0"}`을 돌려주면 모델을 읽은 것입니다.

## 3. Simulator

```bash
# 별도 터미널, API 서버와 같은 API_KEY
API_KEY=my-local-key SIM_INTERVAL_SEC=5 python mes_simulator.py
```

## 4. Dashboard

`http://localhost:8000/dashboard`를 엽니다. 갱신 간격을 줄이려면 API 서버를 `DASHBOARD_REFRESH_INTERVAL=5`와 함께 실행합니다.

## 환경변수

| 변수 | 기본값 | 쓰는 곳 | 용도 |
|---|---|---|---|
| `API_KEY` | 없음 (필수) | API, Simulator | `/predict` 인증 |
| `PREDICTION_THRESHOLD` | `0.5` | API | NG 판정 기준값 |
| `SLACK_WEBHOOK_URL` | 없음 | API | NG 알림 주소 |
| `DASHBOARD_REFRESH_INTERVAL` | `30` | API | Dashboard 갱신 주기(초) |
| `API_BASE_URL` | `http://localhost:8000` | Simulator | 호출할 API 주소 |
| `CSV_PATH` | `data/mes_sample_data.csv` | Simulator | 보낼 데이터 |
| `SIM_INTERVAL_SEC` | `30` | Simulator | 전송 간격(초) |

`.env` 파일에 적어 두어도 읽습니다. `.env`는 Git에 포함되지 않습니다.

## Local에서 되는 것과 안 되는 것

| 되는 것 | 안 되는 것 |
|---|---|
| 예측 API, Dashboard, Simulator | Slack 알림 (Webhook 주소가 있어야 함) |
| Health Check (`/healthz`, `/readyz`) | AWS 배포 흐름 |

Docker로 실행하는 방법은 README에 있습니다. Docker 실행은 2026-10-06에 다시 확인하지 않았습니다.

## 자주 만나는 문제

| 증상 | 원인과 해결 |
|---|---|
| 모든 예측 요청이 `401` | 서버에 `API_KEY`가 없거나 Simulator의 값과 다릅니다 |
| Simulator Log에 `Request failed` | API 서버가 아직 시작 중입니다. `/readyz`를 확인합니다 |
| Dashboard가 "데이터 없음" | 예측이 한 건도 없습니다. Simulator를 실행합니다. 서버를 다시 시작하면 기록이 사라집니다 |
| `pip install`이 공간 부족으로 실패 | TensorFlow 설치 공간이 모자랍니다. 여유 공간을 확보합니다 |
