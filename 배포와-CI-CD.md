이 쪽은 `main`에 Push한 코드가 ECS Fargate에서 실행되기까지의 흐름을 정리합니다. 근거는 [`buildspec.yml`](https://github.com/youneedpython/melting-tank-mlops/blob/main/buildspec.yml), [`taskdef-template.json`](https://github.com/youneedpython/melting-tank-mlops/blob/main/taskdef-template.json), Commit 기록입니다.

![AWS Architecture](https://raw.githubusercontent.com/youneedpython/melting-tank-mlops/main/docs/assets/aws_architecture.png)

## 배포 흐름

```text
GitHub main Push ──▶ CodePipeline ──▶ CodeBuild ──▶ ECR
                          │
                          └─ Deploy Stage ──▶ ECS Fargate Service (새 Image로 Task 교체)
```

| 단계 | 하는 일 | 근거 |
|---|---|---|
| Source | `main` Branch 변경을 감지 | 기존 README |
| Build | Docker Image를 만들어 ECR에 Push, 배포용 파일 `taskdef.json` 생성 | `buildspec.yml` |
| Deploy | CodePipeline의 ECS 배포 Action이 새 Image로 Service를 갱신 | Commit `315d3c5` |

## Build에서 정한 것

- **Image Tag는 `날짜-시각-Commit 번호`입니다.** 예: `20251115-153045-1a2b3c4`. ECR이 Tag 덮어쓰기를 막도록 설정되어 있어 `latest` Tag는 Push하지 않습니다.
- **계정 번호는 저장소에 적지 않습니다.** Build가 실행될 때 `aws sts get-caller-identity`로 조회해 ECR 주소를 만듭니다(2026-10-06 변경, CodeBuild에서는 아직 실행해 보지 않음).
- **CodeBuild는 Build까지만 합니다.** 처음에는 CodeBuild가 ECS 배포 명령까지 실행했지만, 배포는 CodePipeline의 Deploy Stage로 옮겼습니다.

## 실행 환경

| 항목 | 값 |
|---|---|
| 실행 형태 | ECS Fargate, `awsvpc` Network |
| 크기 | 2 vCPU, 메모리 4GB |
| Process | Gunicorn + Uvicorn Worker 2개, Port `8000` |
| Log | CloudWatch Logs `/ecs/melting-tank-api` |
| Region | `ap-northeast-2` |
| Container 사용자 | root가 아닌 `appuser` |

## 저장소에 없는 것

CodePipeline, ALB, ECS Cluster와 Service, VPC는 AWS 콘솔에서 만들어 저장소에 설정 파일이 없습니다. `taskdef-template.json`은 Template으로 남아 있지만 지금 Build에서는 쓰지 않습니다. AWS 환경이 지금도 살아 있는지는 확인하지 않았습니다.
