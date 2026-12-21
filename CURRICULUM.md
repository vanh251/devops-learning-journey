# Curriculum

Phạm vi và mục tiêu nghề nghiệp lấy từ [ROADMAP.md](ROADMAP.md). Bảng dưới đây xác định thứ tự học, điều kiện bắt đầu và đầu ra dùng để review. Chi tiết từng module được bổ sung trong [modules/](modules/README.md) khi bắt đầu phase tương ứng.

| Phase | Chủ đề | Điều kiện bắt đầu | Đầu ra dự kiến |
| --- | --- | --- | --- |
| 01 | [Version Control](modules/01-version-control/README.md) | Biết thao tác cơ bản với terminal hoặc Git | Giải thích lịch sử thay đổi, review một pull request và tạo release có thể truy vết |
| 02 | Linux, Operating System & Programming | Môi trường Linux cô lập và Git cơ bản | Chẩn đoán permissions, process và service bằng logs, rồi tự động hóa một tác vụ nhỏ |
| 03 | Networking & Security Fundamentals | Linux và terminal | Lần theo đường đi của request và phân biệt lỗi DNS, TCP, HTTP hoặc TLS |
| 04 | Server Management | Linux và networking | Triển khai ứng dụng trên Linux, kiểm tra reverse proxy và thực hành restore |
| 05 | Containerization | Linux, networking và ứng dụng chạy local | Build image, chạy ứng dụng cùng database và chẩn đoán lỗi kết nối |
| 06 | CI/CD & Automation | Git, kiểm thử ứng dụng và container fundamentals | Thiết lập pipeline GitHub Actions có kiểm tra, artifact và cách rollback |
| 07 | Cloud Computing | Networking, server management và CI/CD | Giải thích thiết kế AWS gồm network, IAM, compute, storage và các yếu tố chi phí |
| 08 | Infrastructure as Code | Cloud Fundamentals và Linux | Review thay đổi IaC, giải thích state và kiểm tra tính idempotent của cấu hình |
| 09 | Kubernetes & Cloud Native | Containerization, CI/CD, networking và IaC cơ bản | Triển khai workload trên cluster lab và chẩn đoán lỗi pod, service hoặc tài nguyên |
| 10 | Kubernetes Package Management & GitOps | Kubernetes Fundamentals | Quản lý cấu hình triển khai với Helm và giải thích cách Argo CD phát hiện drift |
| 11 | Monitoring & Observability | Ứng dụng đã triển khai, Kubernetes và GitOps cơ bản | Dùng metrics, logs hoặc traces để xác minh một giả thuyết về sự cố |
| 12 | DevSecOps & Reliability Engineering | CI/CD, IaC và Observability | Đề xuất kiểm soát bảo mật, xác định SLO và diễn tập khôi phục |
| 13 | Platform Engineering | Kubernetes, GitOps, Observability và Reliability | Thiết kế một golden path có self-service và xác định cách đánh giá developer experience |
| 14 | Optional Specialization | Nền tảng phù hợp với hướng chuyên sâu đã chọn | Xác định workload, yêu cầu vận hành và một bài kiểm tra phù hợp với hướng chuyên sâu |

Thực hành quyền tối thiểu, quản lý secrets, health checks và đọc logs ngay khi có ứng dụng hoặc môi trường để kiểm tra. Các phase 11 và 12 mở rộng những kỹ năng đã thực hành ở các phase trước.

## Mốc đánh giá

| Mốc | Bằng chứng để review |
| --- | --- |
| DevOps Intern/Fresher | Tự thao tác Git và Linux, lần theo lỗi network hoặc service, demo triển khai ứng dụng, giải thích một pipeline cơ bản và trình bày một incident report |
| Cloud/Cloud Native | Giải thích trade-off về IAM, network và chi phí AWS. Review một thay đổi IaC và chẩn đoán lỗi workload trên cluster lab |
| Platform Engineering | Demo golden path, giải thích quyền truy cập và cách vận hành, xác định chỉ số developer experience |

Mỗi tuần review một kết quả và một khoảng trống. Mỗi tháng thực hiện một đánh giá năng lực. Khi kết thúc một mốc dự án, dùng demo và project review để xác minh đầu ra. Dùng bài thi thực hành và mock interview trước khi đánh giá mức sẵn sàng ứng tuyển. Xem [assessments](assessments/README.md) và [PROGRESS.md](PROGRESS.md).
