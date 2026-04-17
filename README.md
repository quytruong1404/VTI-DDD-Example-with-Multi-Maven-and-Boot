DDD Example with Multi-Module Maven & Spring Boot
📌 Giới thiệu dự án
Dự án này là một ví dụ mẫu minh họa cách áp dụng kiến trúc Thiết kế hướng tên miền (Domain-Driven Design - DDD) trong hệ sinh thái Spring Boot. Hệ thống được tổ chức theo cấu trúc Multi-module Maven, giúp tách biệt rõ ràng các mối quan tâm (Separation of Concerns) và tăng khả năng bảo trì.

🏗 Kiến trúc hệ thống
Dựa trên các module có trong project, hệ thống được phân lớp như sau:

Domain: Chứa các thực thể cốt lõi (Entities) và logic nghiệp vụ. Đây là phần quan trọng nhất, không phụ thuộc vào các công nghệ bên ngoài.

Service: Lớp dịch vụ điều phối logic nghiệp vụ, kết nối giữa Domain và các lớp ngoại vi.

Controller: Lớp giao tiếp (Interface Layer), định nghĩa các RESTful API để người dùng hoặc hệ thống khác tương tác.

AuthServer: Module quản lý xác thực và phân quyền cho hệ thống.

Application: Module cấu hình và khởi chạy ứng dụng (Entry Point).

🛠 Công nghệ sử dụng
Ngôn ngữ: Java 8+

Framework: Spring Boot (Data JPA, Web, Security)

Quản lý dự án: Maven (Multi-module)

Cơ sở dữ liệu: H2 Database (In-memory - tự động khởi tạo khi chạy)

Log: SLF4J & Logback

🚀 Hướng dẫn khởi chạy
1. Yêu cầu hệ thống
Đã cài đặt JDK 8 (hoặc cao hơn).

Đã cài đặt Maven 3.6+.

IDE khuyên dùng: IntelliJ IDEA.

2. Các bước thực hiện
Clone project:

Bash
git clone https://github.com/jenshardt/DDD-Example-with-Multi-Maven-and-Boot.git
Build dự án bằng Maven:

Bash
mvn clean install
Chạy ứng dụng:
Mở file CustomerApplication.java trong module Application và nhấn Run. Ứng dụng sẽ khởi chạy tại cổng mặc định 8080.