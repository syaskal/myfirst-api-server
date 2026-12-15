# 주문 관리 REST API · Jenkins CI/CD · Kubernetes 배포

Spring Boot로 만든 주문 관리 REST API를 **Jenkins 파이프라인으로 빌드해 사내 이미지 레지스트리(Harbor)에 올리고, Kustomize로 Kubernetes에 배포**하는 과정까지 한 저장소에서 다룬 프로젝트입니다.
SKALA 과정의 백엔드 실습 코드를 바탕으로, 이미지 빌드·배포 설정과 CI/CD 파이프라인을 제 환경에 맞게 구성했습니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Language / Framework | Java 21, Spring Boot 4.1, Spring Data JPA, Bean Validation |
| Database | H2 (local · dev), MariaDB (prod) |
| API 문서 | springdoc-openapi (Swagger UI) |
| 모니터링 | Spring Boot Actuator, Micrometer Prometheus |
| 컨테이너 | Docker (`eclipse-temurin:21-jre`), docker buildx |
| CI/CD | Jenkins (Declarative Pipeline), Harbor Registry |
| 배포 | Kubernetes, Kustomize (base + dev/prod overlay) |

<br>

## CI/CD 파이프라인

`Jenkinsfile-CICD-docker` 하나로 커밋부터 배포 확인까지 자동으로 진행됩니다.

```mermaid
flowchart LR
    A[GitHub<br/>main] --> B[Jenkins<br/>Clone]
    B --> C[Maven<br/>package]
    C --> D[docker buildx<br/>build & push]
    D --> E[(Harbor<br/>Registry)]
    D --> F[kustomize edit<br/>set image]
    F --> G["kustomize build<br/>→ kubectl apply"]
    G --> H[rollout status<br/>확인]
```

| 단계 | 하는 일 |
|---|---|
| Clone Repository | GitHub PAT 자격 증명으로 `main` 브랜치를 가져옵니다. |
| Build with Maven | `mvn clean package -DskipTests`로 실행 JAR를 만듭니다. |
| Image Build & Push | `docker buildx build --platform linux/amd64 --push`로 빌드와 푸시를 한 번에 처리합니다. 태그는 `1.0-${BUILD_NUMBER}` 형식이라 빌드마다 이미지가 구분됩니다. |
| Update K8s Manifests | `kustomize edit set image`로 dev overlay의 이미지 태그를 방금 만든 태그로 바꿉니다. |
| Deploy to Kubernetes | `kustomize build \| kubectl apply`로 적용하고, `kubectl rollout status --timeout=180s`로 배포 완료까지 기다립니다. |

- 레지스트리 계정은 Jenkins Credentials(`withCredentials`)로만 주입하고 코드에는 남기지 않았습니다.
- `disableConcurrentBuilds()`로 동시에 두 배포가 겹치지 않게 했고, 빌드가 끝나면 `deleteDir()`로 워크스페이스를 정리합니다.

<br>

## Kubernetes 배포 구성

```
kustomize/
├── base/                 # Deployment, Service 공통 정의
└── overlays/
    ├── dev/              # replicas 1, H2 인메모리 DB
    └── prod/             # replicas 3, MariaDB
```

| 항목 | dev | prod |
|---|---|---|
| replicas | 1 | 3 |
| DB | H2 (in-memory) | MariaDB (`jdbc:mariadb://mariadb:3306/skala`) |
| 설정 주입 | ConfigMap → `/app/config` 마운트 | ConfigMap → `/app/config` 마운트 |

운영을 고려해 넣은 설정은 다음과 같습니다.

- **Readiness / Liveness Probe**: Actuator의 `/actuator/health/readiness`, `/actuator/health/liveness`를 사용해, 준비가 끝나기 전에는 트래픽을 받지 않고 응답이 없으면 컨테이너를 재시작합니다.
- **Graceful Shutdown**: `terminationGracePeriodSeconds: 20`으로 종료 신호 후 처리 중인 요청을 마무리할 시간을 둡니다.
- **Prometheus 수집**: Pod 어노테이션(`prometheus.io/scrape`, `/actuator/prometheus`)으로 메트릭을 자동 수집 대상에 등록합니다.
- **환경별 설정 분리**: 같은 이미지를 쓰고 ConfigMap(`application-prod.yaml`)만 바꿔 dev/prod를 구분합니다.

Kustomize 사용법은 [`kustomize/README.md`](kustomize/README.md)에 단계별로 정리해 두었습니다.

<br>

## 도메인과 주문 상태 흐름

사용자(User), 상품(Product), 주문(Order), 결제(Payment), 배송(Delivery) 다섯 도메인을 JPA 연관관계(`@ManyToOne`, `@OneToOne`)로 연결했습니다.
주문을 만들면 결제·배송 엔티티가 `PENDING` 상태로 함께 생성되고, 주문 상태는 Enum의 `next()`로 한 단계씩 전이됩니다.

```mermaid
stateDiagram-v2
    direction LR
    ORDER_COMPLETED --> PAYMENT_PENDING
    PAYMENT_PENDING --> PAYMENT_COMPLETED
    PAYMENT_COMPLETED --> DELIVERY_PENDING
    DELIVERY_PENDING --> DELIVERY_COMPLETED
```

- 주문 생성·상태 전이는 `@Transactional` 서비스 메서드에서 처리하고, 상태 변경은 변경 감지(dirty checking)로 저장됩니다.
- 조회 메서드는 클래스 레벨 `@Transactional(readOnly = true)`로 묶었습니다.

<br>

## 주요 API

| 리소스 | 엔드포인트 |
|---|---|
| 사용자 | `GET/POST /api/users`, `GET/PUT/DELETE /api/users/{id}` |
| 상품 | `GET/POST /api/products`, `GET/PUT/DELETE /api/products/{id}`, 상태별·사용자별 조회 |
| 주문 | `GET/POST /api/orders`, `GET/DELETE /api/orders/{id}`, `GET /api/orders/user/{userId}`, `POST /api/orders/{id}/next-status` |
| 결제 | `GET /api/payments`, `GET /api/payments/{id}`, `POST /api/payments/{id}/complete` |
| 배송 | `GET /api/deliveries`, `GET /api/deliveries/{id}`, `POST /api/deliveries/{id}/complete` |
| 비동기 실습 | `GET /api/void`, `/api/future`, `/api/sync`, `/api/multiple` (`@Async` 동작 비교) |
| Probe 검증 | `GET/POST /api/probe` (`AvailabilityChangeEvent`로 Liveness·Readiness 상태를 바꿔 k8s Probe 동작 확인) |

전체 명세는 실행 후 Swagger UI에서 확인할 수 있습니다.

<br>

## 로컬 실행

```bash
mvn spring-boot:run
```

- API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html
- H2 콘솔: http://localhost:8080/h2-console
- 기본 프로필은 `local`(H2)입니다. MariaDB로 띄우려면 `--spring.profiles.active=local-mariadb`를 사용합니다.

컨테이너 이미지를 직접 만들 때는 아래 스크립트를 씁니다.

```bash
mvn clean package -DskipTests
./docker-build.sh   # STUDENT_NUM 환경변수 필요
./docker-push.sh    # CLASS_NAME, DOCKER_REGISTRY_USER, DOCKER_REGISTRY_PASSWORD 환경변수 필요
```

<br>

## 프로젝트 구조

```
src/main/java/com/sk/skala/myapp
├── controller/   # REST API (User, Product, Order, Payment, Delivery, Async)
├── service/      # 비즈니스 로직, 트랜잭션 경계
├── repository/   # Spring Data JPA
├── domain/       # 엔티티와 상태 Enum
├── dto/          # 요청·응답 DTO
├── probe/        # Liveness·Readiness 상태 전환 API, 커스텀 HealthIndicator
└── config/       # @Async 스레드 풀, RestTemplate, 설정 프로퍼티
k8s/              # kubectl로 직접 적용하는 매니페스트
kustomize/        # base + dev/prod overlay
Jenkinsfile-CICD-docker
Dockerfile
실습-가이드.md     # 주문·결제·배송 기능 구현 가이드
```
