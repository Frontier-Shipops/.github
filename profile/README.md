# ShipOps

입출항 기록이 어느 선박의 것인지 AI가 후보를 추천하고, 운영자가 확정하는 서비스입니다.

> 아래는 예상 구조로 검증된 구조가 아닙니다.(대략적 참고만)

## 저장소

| 저장소 | 내용 | 배포 위치 |
|---|---|---|
| `shipops-app` | 웹, API, 선박 추론, Lambda | Amplify, EKS, Lambda |
| `shipops-ml` | 전처리, 모델 학습, 평가 | EKS Job |
| `shipops-infra` | AWS 인프라 (Terraform) | AWS |
| `shipops-gitops` | 배포 설정 (Helm, Argo CD) | EKS |

## 폴더 구조

### shipops-app
```
shipops-app/
├── web/                 # 웹 화면 (Amplify)
├── apps/                # 상시 실행 서비스 (EKS), 서비스마다 Dockerfile 포함
│   ├── intake-api/      # 자동 접수 API
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   ├── review-api/      # 검토·관리 API (이하 같은 구성)
│   ├── inference/       # 선박 추론 서버
│   ├── consumer/        # SQS 메시지 처리
│   └── aiops-worker/    # 장애 분석
├── functions/           # 이벤트 실행 함수 (Lambda)
│   ├── collector/       # 입출항 기록 수집
│   ├── normalizer/      # 데이터 정규화
│   └── hold/            # 보관·조회
└── .github/workflows/   # 테스트, 이미지 빌드
```

### shipops-ml
```
shipops-ml/
├── src/
│   ├── features/        # 선박명 정규화, 특징 생성
│   ├── training/        # LightGBM, XGBoost, 로지스틱 회귀
│   └── evaluation/      # 모델 비교
├── functions/           # 학습 작업 제출, 실험 연동 (Lambda)
├── configs/             # 실험 설정
├── notebooks/           # 데이터 탐색
├── tests/
└── Dockerfile           # 학습 Job 이미지
```

### shipops-infra
```
shipops-infra/
├── envs/
│   └── dev/
│       ├── network/     # VPC, 서브넷, VPN
│       ├── security/    # IAM, Cognito, Secrets Manager
│       ├── eks/         # EKS, ECR
│       └── data/        # DynamoDB, S3, SQS, Lambda 설정
└── .github/workflows/   # Terraform plan
```

### shipops-gitops
```
shipops-gitops/
├── bootstrap/           # Argo CD 시작점
├── charts/service/      # 공통 Helm 차트
├── apps/                # 서비스별 이미지 버전, Pod 수
├── platform/            # Karpenter, KEDA, Prometheus, Loki
└── runbooks/            # 장애 대응 문서
```

## 작업 규칙

- `main`에 직접 올리지 않고 PR로 합칩니다.
- AWS 키, `.env`, `terraform.tfstate`는 올리지 않습니다.
