# Moodot — AWS 비동기 처리 아키텍처

사용자의 기록을 저장하고, Rule 판단에 따라 필요한 경우 OpenAI API로 AI 메시지를 생성하는 서비스입니다.
AI 처리는 API 요청과 분리된 비동기 Worker(SQS + ECS Fargate)에서 수행합니다.

> 3인 팀 저장소 [moodot](https://github.com/mintaka-04/Moodot)을 바탕으로, 제가 맡은 AWS 인프라 전환과 성능 개선 작업을 이어서 진행한 저장소입니다.
> Frontend(Next.js)는 팀원과 함께 작성했고, CI(`ci.yml`)는 팀에서 구성했습니다.
> AWS 인프라 구성, api-server, Worker(rule-worker · ai-worker)의 동시성과 Connection 설정, CD 파이프라인(GitHub OIDC 포함), 부하 테스트(`load-test/`)는 제가 담당했습니다.

**📄 포트폴리오: [병목 분석 및 DB Connection Capacity 최적화](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments)**
k6 부하 테스트로 병목을 단계적으로 찾고, 리소스 확장만으로 해결되지 않는 문제를 애플리케이션 처리 구조와 DB 접근 구조까지 추적해 개선한 과정을 정리했습니다.

<br>

## Architecture

![Moodot 최종 아키텍처](https://cloud-portfolio-lyart.vercel.app/assets/images/bottleneck_experiments/v7/v7-diagram.png)

| 구성 요소 | 역할 | 실행 환경 |
|---|---|---|
| Frontend | Next.js 웹 앱 | Vercel |
| api-server | 기록 생성·조회 API (Node.js · Express) | ECS · ALB 뒤 |
| rule-worker | 이벤트 큐를 소비해 AI 처리 필요 여부 판단 (Python · asyncio) | ECS Fargate · Auto Scaling |
| ai-worker | AI 큐를 소비해 OpenAI API로 메시지 생성 (Python · asyncio) | ECS Fargate · Auto Scaling |
| Queue | Worker 간 비동기 전달, 실패 메시지 격리 | SQS · DLQ |
| Database | 애플리케이션 데이터 (asyncpg · pg) | RDS PostgreSQL |

아키텍처가 버전별로 어떻게 바뀌었는지는 [Architecture History](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments/diagrams.html)에 정리했습니다.

<br>

## My Role

3인 팀 프로젝트에서 **AWS Infrastructure / Performance**를 맡았습니다. (약 4개월)

- AWS 아키텍처 개선 — EC2 → ECS Fargate 전환, SQS 기반 Worker 분리, Supabase → RDS 이전
- k6 부하 테스트 설계·수행 및 CloudWatch 지표로 병목 분석
- ECS Auto Scaling 정책, Task 수, DB Connection Pool 설정 조정

<br>

## Key Results

최종 구성(v5.1) 기준입니다. 상세 조건과 원본 데이터는 [최종 검증](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments/results.html)에 있습니다.

| 테스트 | 조건 | 결과 |
|---|---|---|
| 표준 점진적 부하 테스트 | k6 · 10 → 30 → 50 → 100 VU · 14.5분 | API 요청 에러율 **0%** (총 29,288건) |
| Soak Test | k6 · 50 VU · 30분 · v5.0과 동일 조건 | RDS Connection FATAL **2,576 → 0** |

최종 Connection 구성: api-server 1 × Pool 10, rule-worker 최대 9 × Pool 4, ai-worker 최대 9 × Pool 2
→ 이론상 최대 64 Connection (RDS `max_connections` 79 이내)

<br>

## Repository Structure

```
.
├── app/ components/ lib/   # Frontend (Next.js) — Vercel 배포
├── api-server/             # API 서버 (Express) + Dockerfile
├── service/                # Worker (Python) + Dockerfile
│   ├── main.py             #   rule-worker
│   └── worker.py           #   ai-worker
├── load-test/              # k6 부하 테스트
│   ├── baseline.js         #   베이스라인
│   ├── gradual.js          #   표준 점진적 부하 테스트
│   ├── soak.js             #   Soak Test
│   └── results/            #   테스트 결과 (JSON · HTML 리포트)
└── .github/workflows/      # CI/CD
```

<br>

## CI/CD

| Workflow | 트리거 | 내용 |
|---|---|---|
| `ci.yml` | `main`, `develop` push · PR | Frontend 빌드·테스트 (Node 20), Worker 테스트 (Python 3.12) |
| `cd-api-server.yml` | `develop` push (`api-server/**` 변경 시) | Docker 이미지 빌드 → ECR push → Task Definition 갱신 → ECS 배포 |
| `cd.yml` | `develop` push (`service/**` 변경 시) | Docker 이미지 빌드 → ECR push → rule-worker · ai-worker ECS 서비스 배포 |

AWS 인증은 Access Key 대신 GitHub OIDC로 IAM Role을 assume합니다.

<br>

## Limitations

- API 에러율 0%는 요청 접수 기준입니다. OpenAI RPD 제한으로 AI 작업 Queue 적체가 남아 있으며, 표준 부하 테스트에서 ai-queue에 최대 11,227건이 쌓였습니다.
- AWS 프리티어 종료 후 비용 방지를 위해 인프라 리소스를 중지·삭제했습니다. 모든 수치는 테스트 당시 수집한 지표와 로그 기준입니다.
- AWS 리소스(ECS, SQS, RDS, ALB 등)는 콘솔에서 수동으로 구성했으며, IaC(Terraform 등)는 적용하지 않았습니다. 자동화 범위는 애플리케이션 빌드·배포(GitHub Actions)까지입니다.
- 백업·복구, 장애 대응 등 운영 관점의 한계는 포트폴리오의 [Operations Retrospective](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments)에 정리했습니다.
