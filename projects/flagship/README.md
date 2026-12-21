# Dự án full-stack xuyên suốt

Mục tiêu là đưa một ứng dụng có database từ môi trường local đến mô hình vận hành có thể quan sát, khôi phục và triển khai lặp lại. Ưu tiên tích hợp ứng dụng hiện có của người học. Nếu bắt đầu dự án mới, stack đề xuất là Next.js, NestJS và PostgreSQL. Nginx được đưa vào ở mốc triển khai Linux.

| Mốc | Phạm vi | Tiêu chí review |
| --- | --- | --- |
| 1. Local Application | Chạy ứng dụng và PostgreSQL trên máy phát triển | Có thể chạy lại từ hướng dẫn và thực hiện một luồng đọc/ghi |
| 2. Manual Deployment | Triển khai trên Linux lab với SSH, Nginx và systemd | Đi qua reverse proxy, đọc được service logs và xác minh lần khởi động lại |
| 3. Containerization | Đóng gói bằng Docker và chạy với Compose | Build lặp lại được, app kết nối database và dữ liệu tồn tại khi tạo lại container |
| 4. Automated Delivery | Dùng GitHub Actions để kiểm tra, build và triển khai | Pipeline phát hiện lỗi, truy vết được artifact và có bằng chứng về rollback |
| 5. Cloud Deployment | Thiết kế triển khai AWS và kiểm tra trong phạm vi được phê duyệt | Có sơ đồ, kiểm tra quyền và kết nối, ước tính chi phí và có kế hoạch cleanup |
| 6. Infrastructure Automation | Dùng Terraform hoặc OpenTofu cho IaC, Ansible cho cấu hình | Review được plan, giải thích state và xác minh chạy lại cấu hình |
| 7. Cloud Native Application | Triển khai trên Kubernetes với Helm và Argo CD | Xác minh health, cấu hình môi trường và cách phát hiện hoặc xử lý drift |
| 8. Production Engineering | Bổ sung observability, security, scaling, backup và disaster recovery | Demo chẩn đoán sự cố, khôi phục dữ liệu và đối chiếu với mục tiêu reliability |
| 9. Internal Developer Platform | Xây dựng golden path và luồng self-service qua developer portal | Một developer có thể tạo và triển khai service mẫu theo quyền được cấp |

## Bố cục

- [app/](app/README.md) chứa mã nguồn và hướng dẫn phát triển local.
- [infra/](infra/README.md) chứa cấu hình triển khai được thêm theo mốc.
- [docs/](docs/README.md) chứa sơ đồ, ADR và runbook.

Khi bắt đầu mỗi mốc, dùng [mẫu project documentation](../../templates/project-documentation.md) để xác định yêu cầu, kiến trúc, nhiệm vụ, kiểm thử, tình huống sự cố, bảo mật và deliverables. Dùng Git tags cho các mốc đã review. GitHub Actions sẽ dùng `.github/workflows/` ở gốc repository khi đến mốc 4.
