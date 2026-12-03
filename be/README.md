# SampleOnlineShopping

Backend của dự án thương mại điện tử, hiện gồm các service Spring Boot độc lập. Mỗi service có Gradle build riêng, package riêng và có thể build/chạy độc lập.

## Các service

- `services/catalog-service/`: quản lý sản phẩm; dùng Spring MVC, Spring Security Resource Server, Spring Data JPA, PostgreSQL và Flyway.
- `services/auth-service/`: service tối giản cấu hình xác thực JWT từ Firebase. Hiện chưa có các tầng nghiệp vụ hay API đăng nhập riêng.

## Chiều phụ thuộc

Catalog service tổ chức theo Clean Architecture. Mũi tên dưới đây biểu diễn **phụ thuộc mã nguồn**:

```text
presentation ──> application ──> domain
presentation ─────────────────> domain
infrastructure ────────────────> domain
infrastructure ────────────────> application (Spring bean wiring)
```

- `domain` chứa mô hình, quy tắc nghiệp vụ và port `ProductRepository`; không phụ thuộc vào Spring hay persistence.
- `application` chứa use case và DTO nghiệp vụ; use case gọi port trong `domain`.
- `presentation` nhận HTTP request, gọi use case và chuyển kết quả thành HTTP response.
- `infrastructure` triển khai port repository bằng JPA, đồng thời chứa cấu hình Spring và xử lý bảo mật.
- `CatalogApplication` khởi động ứng dụng; cấu hình Spring tạo và kết nối các bean, chẳng hạn use case với repository adapter.

Luồng xử lý lúc chạy đi theo chiều gọi ngược qua port:

```text
HTTP request
  -> ProductController
  -> use case
  -> ProductRepository (domain port)
  -> JpaProductRepositoryAdapter
  -> SpringDataProductRepository
  -> PostgreSQL
```

Adapter thuộc `infrastructure` triển khai interface do `domain` định nghĩa. Vì vậy use case chỉ biết interface, không phụ thuộc trực tiếp vào JPA hay PostgreSQL.

## Cấu trúc thư mục

```text
be/
└── services/
    ├── catalog-service/
    │   ├── build.gradle.kts
    │   ├── gradlew
    │   └── src/
    │       ├── main/
    │       │   ├── java/com/truongngo/catalog/
    │       │   │   ├── CatalogApplication.java
    │       │   │   ├── application/
    │       │   │   │   ├── dto/
    │       │   │   │   └── usecase/
    │       │   │   ├── domain/
    │       │   │   │   ├── exception/
    │       │   │   │   ├── model/
    │       │   │   │   └── repository/
    │       │   │   ├── infrastructure/
    │       │   │   │   ├── config/
    │       │   │   │   ├── persistence/
    │       │   │   │   └── security/
    │       │   │   └── presentation/
    │       │   │       ├── exceptionhandler/
    │       │   │       └── rest/dto/
    │       │   └── resources/
    │       │       ├── application.yml
    │       │       └── db/migration/
    │       └── test/java/com/truongngo/catalog/
    │           ├── application/usecase/
    │           ├── config/
    │           └── presentation/rest/
    └── auth-service/
        ├── build.gradle.kts
        ├── gradlew
        └── src/main/
            ├── java/com/truongngo/auth/
            │   ├── AuthApplication.java
            │   └── infrastructure/config/SecurityConfig.java
            └── resources/application.yml
```

Trong `catalog-service`, `application/` chứa command DTO và use case; `domain/model/` chứa mô hình nghiệp vụ; `domain/repository/` chứa port repository. `infrastructure/persistence/` ánh xạ entity và triển khai truy cập dữ liệu; `infrastructure/config/` cấu hình bean và bảo mật. `presentation/rest/` chứa controller và DTO HTTP, còn `presentation/exceptionhandler/` xử lý lỗi API. Migration Flyway nằm trong `src/main/resources/db/migration/`; kiểm thử use case và API nằm trong `src/test/`.

`auth-service` hiện chỉ có điểm khởi động, cấu hình Spring Security Resource Server và cấu hình JWT; chưa có các package `application`, `domain`, `persistence` hay `presentation`.

## Build và test

Mỗi service là một Gradle project riêng. Ví dụ với catalog:

```sh
cd services/catalog-service
./gradlew build
```

Với auth:

```sh
cd services/auth-service
./gradlew build
```

Cả hai service dùng Java 17. Cấu hình JWT tham chiếu Firebase qua biến môi trường `FIREBASE_PROJECT_ID`; catalog còn cần PostgreSQL theo cấu hình trong `application.yml`.
