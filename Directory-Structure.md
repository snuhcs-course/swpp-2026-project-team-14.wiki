```
swpp-2026-project-team-14/
├── README.md
├── .gitignore
│
├── backend/                       # Django API 서버
│   ├── manage.py
│   ├── config/
│   ├── apps/                      # users·body_profiles·wardrobe·outfits·fittings·usage
│   ├── body_analysis/             # 체형 추론
│   ├── recommendation/            # 코디 점수·규칙·의도 해석
│   ├── tests/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .dockerignore
│
├── frontend/                      # Android 앱
│   ├── app/
│   ├── gradle/
│   ├── build.gradle.kts
│   └── ...
│
├── .github/
│   └── workflows/
│       ├── backend-ci.yaml        # Django 테스트
│       ├── backend-release.yaml   # 이미지 빌드·GHCR push·배포 태그 갱신
│       └── frontend-ci.yaml       # Android 테스트·APK 빌드
│
├── infra/
│   ├── argocd/
│   │   ├── team14.yaml            # 애플리케이션 배포
│   │   └── monitoring.yaml        # 모니터링 Application
│   ├── monitoring/                # Prometheus·Alertmanager·exporter·Kakao 알림
│   ├── tests/                     # 경보·백업 회귀 검증
│   └── apps/                      # Argo CD가 감시하는 평면 매니페스트
│       ├── namespace.yaml
│       ├── config.yaml
│       ├── backend.yaml           # Deployment·Service·마이그레이션·상태 확인
│       ├── mysql.yaml             # MySQL Deployment·Service
│       ├── storage.yaml           # MySQL·의류 사진 PVC
│       ├── backup.yaml            # MySQL·의류 사진 백업 CronJob/PVC
│       ├── mysqld-exporter.yaml    # MySQL 상태 메트릭
│       └── ingress.yaml
│
└── docs/
    ├── body-analysis/
    ├── deployment/
    ├── login/
    ├── recommendation/
    ├── testing/
    ├── tryon/
    └── wardrobe/
```

- ArgoCD는 infra/apps/ 내부의 변경 사항을 감지합니다.
- backend/와 frontend/에 애플리케이션 실제 코드를 수정합니다.
- CI는 테스트·빌드를 검증하고, backend-release는 main의 이미지 빌드·GHCR push·배포 태그를 갱신합니다.
