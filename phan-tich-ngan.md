# Phân tích ngắn

Trong Spring Boot, khi thêm các thư viện thuộc hệ sinh thái Spring như `spring-boot-starter-validation`, chúng ta thường không cần ghi rõ `version` vì plugin Spring Boot đã quản lý sẵn phiên bản thông qua **BOM** (`spring-boot-dependencies`). Cơ chế này giúp các thư viện tương thích với nhau, giảm lỗi xung đột phiên bản và làm file `build.gradle` gọn hơn.

Trong bài này, `spring-boot-starter-validation` phải dùng `implementation` vì đây là thư viện cần có khi biên dịch và chạy ứng dụng. Với Lombok, cách khai báo đúng là `compileOnly` và `annotationProcessor` vì Lombok chỉ hỗ trợ sinh mã lúc biên dịch, không cần đóng gói vào file chạy cuối cùng.
