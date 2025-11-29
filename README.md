
## 프로젝트 개요
  #### 배달플랫폼 서비스 개발 프로젝트
---

## 기술 스택

- **Java 11**
- **Spring Boot 2.x**
- **Spring Data JPA**
- **MySQL8**
- **Lombok**
- **Gradle**
- **Swagger**

---
```plaintext
delivery-project-main/
├── docker-compose/
│   └── mysql/
│       └── docker-compose.yaml        # MySQL 실행 환경
└── service/
    └── service/
        ├── build.gradle
        ├── settings.gradle            # 멀티 모듈 include
        ├── gradlew / gradlew.bat
        │
        ├── common/                    # 공통 유틸/응답/에러/예외
        ├── db/                        # JPA 엔티티/ENUM/기본 모델
        ├── api/                       # 배달 서비스 API 서버
        ├── account/                   # 인증/토큰 서버
        ├── apigw/                     # Spring Cloud Gateway
        ├── store-admin/               # 점주 관리자 웹 서비스
        └── rabbitmq/                  # RabbitMQ compose 설정
```
