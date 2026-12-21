# Hands-on Lab — Tích hợp hai nhánh thay đổi runbook

**VC-L01 · 35–50 phút.** Quay về [module Version Control](../../../modules/01-version-control/README.md).

## Môi trường

Dùng Git trong PowerShell hoặc WSL2. Tạo một thư mục trống bên ngoài workspace học tập, khởi tạo Git với nhánh `main` và dùng danh tính Git riêng cho repository thử nghiệm nếu cần. Kiểm tra các thông tin sau trước khi tạo commit.

```text
git --version
git rev-parse --show-toplevel
git branch --show-current
git remote -v
```

Đường dẫn phải trỏ đúng thư mục thử nghiệm, nhánh ban đầu là `main` và danh sách remote trống. Dùng nội dung giả. Mọi thay đổi của lab diễn ra local.

## Các bước thực hành

Hai người cùng chỉnh runbook cho một ứng dụng web. Một người muốn giữ endpoint để xác nhận hệ thống đang chạy. Người còn lại muốn phân biệt khi nào hệ thống sẵn sàng nhận traffic.

| Bước | Thao tác | Điểm kiểm tra |
| --- | --- | --- |
| 1 | Tạo commit baseline trên `main` với một file `runbook.md` chứa dòng `Kiểm tra trước khi triển khai: /health`. Tạo nhánh `docs/readiness` từ baseline. | Hai nhánh bắt đầu từ cùng một commit. |
| 2 | Trên `docs/readiness`, đổi dòng đó thành `Sẵn sàng nhận traffic: /ready` rồi stage. Thêm một dòng mới giải thích khi nào dùng endpoint, giữ dòng mới unstaged và dự đoán commit đầu tiên sẽ chứa gì. | Lưu staged diff và unstaged diff trước commit. Đối chiếu dự đoán với commit thực tế. Sau đó commit dòng giải thích riêng để working tree sạch. |
| 3 | Quay về `main`. Sửa chính dòng baseline thành `Tiến trình đang chạy: /health` và commit. | Log thể hiện hai nhánh có lịch sử tách ra từ baseline. |
| 4 | Chọn hướng tích hợp trên nhánh tài liệu. Trước khi thao tác, ghi vì sao bạn chọn merge hoặc rebase và dự đoán lịch sử sau tích hợp. | Nếu gặp conflict, dừng để ghi triệu chứng, giả thuyết và phép kiểm tra đã chọn trước khi chỉnh file. |
| 5 | Hoàn tất tích hợp sao cho runbook vẫn mô tả được mục đích của cả hai endpoint. Review diff của nhánh tài liệu so với `main`. | Working tree sạch, diff đúng phạm vi và lịch sử phù hợp với cách tích hợp đã chọn. |

Để quan sát trạng thái, chọn lệnh phù hợp trong số `git status`, `git diff`, `git diff --staged`, `git show` và `git log --oneline --graph --all`.

## Bằng chứng và cleanup

Nộp hai diff trước commit, phần liên quan của commit đầu tiên, log trước/sau và một đoạn giải thích cách bạn nhận biết conflict và xác nhận cả hai yêu cầu còn đúng. Ghi mức gợi ý đã dùng. Giữ thư mục thử nghiệm đến khi review xong. Sau đó có thể xóa thủ công đúng thư mục thử nghiệm đã xác nhận.
