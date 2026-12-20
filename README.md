# Báo cáo khắc phục lỗi cấu hình `.gitlab-ci.yml` (User Service)

## 1. Cấu hình ban đầu bị lỗi
```yaml
stages:
build_app

build_job:
stage: build_app
script:
- ./gradlew clean build -x test
```

## 2. Phân tích nguyên nhân lỗi
1. **Thiếu định nghĩa Docker `image`:**
   - File `.gitlab-ci.yml` không khai báo `image` chứa môi trường Java (JDK 17) và Gradle.
   - Khi chạy trên GitLab Runner mặc định (Docker executor), container sử dụng image cơ sở mặc định không có sẵn công cụ build Java/Gradle, khiến pipeline thất bại ngay khi khởi chạy lệnh build (`command not found`).
2. **Sai cú pháp khai báo mảng cho `stages`:**
   - `stages` trong GitLab CI yêu cầu kiểu dữ liệu mảng (YAML sequence/list).
   - Đoạn mã gốc thiếu dấu `- ` trước `build_app`, khiến YAML hiểu sai `stages` là một chuỗi đơn (`string`) thay vì danh sách stage.
3. **Thụt lề YAML và quyền thực thi script:**
   - Các khóa con trong `stages`, `build_job`, `script` cần được thụt lề chuẩn (2 dấu cách mỗi cấp) để YAML phân tích đúng cấu trúc phân cấp.
   - Bổ sung `chmod +x ./gradlew` ở `before_script` để đảm bảo script Gradle Wrapper luôn có quyền thực thi trên môi trường Linux.

## 3. Cách khắc phục
- Bổ sung `image: gradle:jdk17` ở đầu file.
- Sửa `stages` sang cú pháp mảng chuẩn (`- build_app`).
- Chuẩn hóa thụt lề 2 dấu cách cho toàn bộ cấu trúc YAML.
- Cấp quyền thực thi cho `./gradlew` trước khi chạy lệnh `./gradlew clean build -x test`.

## 4. File `.gitlab-ci.yml` sau khi sửa
```yaml
image: gradle:jdk17

stages:
  - build_app

build_job:
  stage: build_app
  before_script:
    - chmod +x ./gradlew
  script:
    - ./gradlew clean build -x test
```
