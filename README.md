# Delivery Service (배달 서비스 모의 프로젝트)

사용자(고객)의 주문부터 가게 접수, 라이더 배정, 배달 완료까지의 전체 플로우를  
연습해보기 위해 만든 **배달 서비스 모의 프로젝트**입니다.

주문/정산/가게/라이더 도메인을 나누고, 모듈을 분리해서  
**확장성과 유지보수성**을 고려해 설계했습니다.

---

## 1. 주요 기능

- **주문 도메인**
    - 고객이 메뉴를 선택해서 주문 생성
    - 주문 상태 흐름: `ORDERED -> ACCEPTED -> COOKING -> PICKED_UP -> DELIVERED -> COMPLETED`
- **가게(Store) 도메인**
    - 가게 정보/메뉴 관리
    - 가게별 주문 수락/거절
- **라이더(Rider) 도메인**
    - 배달 가능 라이더 조회
    - 주문에 라이더 배정, 진행 상태 변경
- **정산/로그 도메인 (선택 구현)**
    - 주문 금액/수수료 계산
    - 배달 완료 기준 정산 이력 저장
- **공통 기능**
    - 공통 응답 규격 / 에러 코드
    - 로그인/권한 체크 (고객/가게/라이더 구분) – JWT 기반

> 실제 서비스와 동일한 복잡도를 목표로 하기보다는,  
> **“도메인 나누기 + 계층 분리 + API 설계”**를 연습하는 데 초점을 맞췄습니다.

---

## 2. 기술 스택

- **Language**: Java 21
- **Framework**: Spring Boot 3.x
- **Web**: Spring MVC (Spring Web)
- **DB**: MySQL(or MariaDB)
- **ORM**: Spring Data JPA
- **Auth**: Spring Security + JWT
- **Infra**: Docker / Docker Compose
- **Build**: Gradle (Kotlin DSL 또는 Groovy)
- **etc.**
    - Lombok
    - Spring Validation
    - Swagger / SpringDoc OpenAPI

> 실제 회사 환경에서 많이 쓰는 **Spring + JPA + MySQL + JWT** 조합을 기준으로 설계했습니다.

---

## 3. 아키텍처 개요

배달 서비스는 대략 다음 흐름으로 동작합니다.

1. **고객**이 앱/웹에서 메뉴를 선택하고 주문 생성
2. 주문 생성 시 **주문 도메인(Order)**에서 주문 엔티티 생성
3. 해당 주문이 속한 **가게(Store)** 에서 주문을 수락/거절
4. 주문이 수락되면 **라이더(Rider)** 도메인에서 배달 가능 라이더를 찾고 배정
5. 라이더가 픽업/배달 완료 상태로 변경
6. 최종적으로 주문 상태가 `COMPLETED` 가 되면,  
   필요 시 **정산 도메인(정산 테이블)**에서 정산 이력 저장

각 도메인은 **Core 모듈**에 도메인/Repository 중심으로 모으고,  
**API 모듈**에서는 HTTP 요청/응답, 인증/인가, DTO 변환 등  
“바깥 세상과의 입출력”만 담당하도록 분리했습니다.

---

## 4. 모듈 구조

```text
delivery-project/
├── settings.gradle
├── build.gradle                       # 루트 공통 Gradle 설정
├── docker-compose/
│   └── mysql/docker-compose.yaml      # Local MySQL 컨테이너
│
├── common                             # 공통 모듈 (공통 응답/예외/에러코드)
│   ├── build.gradle
│   └── src/main/kotlin/org.delivery.common
│       ├── annotation                 # @Business, @Converter, @UserSession
│       ├── api                        # Api<T>, Result<T> 등 공통 응답 규격
│       ├── error                      # ErrorCode, TokenErrorCode, UserErrorCode
│       └── exception                  # ApiException, ApiExceptionIfs
│
├── db                                 # 도메인 + 엔티티 + JPA 저장소 모듈
│   ├── build.gradle
│   └── src/main/kotlin/org.delivery.db
│       ├── store                      # StoreEntity, StoreRepository
│       ├── storemenu                  # StoreMenuEntity, Repository
│       ├── storeuser                  # StoreUserEntity, Repository
│       ├── user                       # UserEntity, Repository
│       ├── userorder                  # UserOrderEntity, Repository
│       └── userordermenu              # UserOrderMenuEntity, Repository
│
├── account                            # 인증 서버(JWT 발급/검증)
│   ├── build.gradle
│   └── src/main/kotlin/org.delivery.account
│       ├── config                     # Swagger, ObjectMapper 설정
│       ├── common                     # 공통 log
│       └── domain/token
│           ├── business               # 토큰 발급/검증 비즈니스 로직
│           ├── controller             # TokenInternalApiController (내부 호출용)
│           ├── controller/model       # TokenValidationRequest/Response
│           ├── convert                # TokenConverter
│           ├── helper                 # JwtTokenHelper
│           └── model                  # TokenDto
│
├── api                                # 사용자 앱용 REST API
│   ├── build.gradle
│   └── src/main/kotlin/org.delivery.api
│       ├── config
│       │   ├── jpa                    # JPA 설정 (db 모듈 연결)
│       │   ├── swagger                # API 문서 자동화
│       │   ├── rabbitmq               # RabbitMQ 설정
│       │   └── web                    # Interceptor, WebMvc 설정
│       ├── common                     # 공통 Mapper, Log
│       └── domain/userorder
│           ├── controller             # 주문 생성/조회 API
│           ├── controller/model       # 주문 요청/응답 DTO
│           ├── business               # 주문 유즈케이스
│           └── converter              # Entity ↔ DTO 변환
│
├── apigw                              # API Gateway
│   ├── build.gradle
│   └── src/main/kotlin/com.delivery.apigw
│       ├── config                     # ObjectMapper, Gateway 설정
│       └── account/model              # 토큰 검증 요청/응답 DTO
│
├── store-admin                        # 점주/관리자 웹(Thymeleaf)
│   ├── build.gradle
│   └── src/main/java/org.delivery.storeadmin
│       ├── config
│       │   ├── jpa                    # JPA 설정
│       │   ├── rabbitmq               # RabbitMQ 설정
│       │   ├── security               # 로그인/권한 관리
│       │   └── objectmapper           # JSON 설정
│       ├── domain
│       │   ├── authorization          # 관리용 인증 (UserSession)
│       │   ├── store                  # 점주/매장 기능
│       │   ├── storemenu              # 메뉴 정보
│       │   ├── userorder              # 주문 수신 서비스 로직
│       │   └── userordermenu          # 주문 상세 메뉴 처리
│       └── presentation
│           ├── PageController         # 웹 페이지 라우터
│           └── templates              # Thymeleaf 화면 (main.html, order.html)
│
└── rabbitmq                           # RabbitMQ 도커 구성
    └── docker-compose.yaml            # 관리 콘솔 + 브로커 설정
```
