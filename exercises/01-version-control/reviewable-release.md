# Independent Exercise — Đưa thay đổi qua review và đánh dấu release

**VC-E01 · 45–75 phút.** Bài tập của [module Version Control](../../modules/01-version-control/README.md).

## Bối cảnh và yêu cầu

Một nhóm chuẩn bị phát hành bản vá tài liệu cho ứng dụng web phiên bản `v0.1.0`. Bạn phụ trách thay đổi runbook và kiểm soát chất lượng commit bằng Husky.

- Tạo repository thử nghiệm mới bên ngoài workspace, có một Node.js package tối thiểu và một commit baseline cho `v0.1.0`. Dùng dữ liệu giả và cấu hình ở phạm vi repository.
- Đề xuất quy ước Conventional Commits và tự thiết lập một hook Husky kiểm tra một quy tắc có thể kiểm chứng trong quy ước đó. Chuẩn bị thay đổi tài liệu trên feature branch. Giữ thay đổi runbook và thay đổi tooling trong các commit riêng để dễ review.
- Tạo PR từ feature branch vào `main` trong repository GitHub thử nghiệm do bạn quản lý. Nếu làm local, viết bản mô phỏng với base, head, diff và nhận xét review. Dùng phiên bản GitHub để luyện trực tiếp thao tác trên giao diện.
- Review phạm vi thay đổi, tích hợp nội dung đã review và tạo release tag theo Semantic Versioning trên commit tương ứng ở `main`. Giải thích mức tăng phiên bản đã chọn. Giữ lịch sử đã chia sẻ để người khác có thể truy vết.
- Tạo clone mới từ bản đã tích hợp. Thiết lập theo hướng dẫn bạn viết rồi thử một commit hợp lệ và một commit vi phạm có chủ đích. Giữ các commit thử trong clone này.

## Tiêu chí chấp nhận

| Tiêu chí | Bằng chứng cần nộp |
| --- | --- |
| Thay đổi có thể review | Base/head, tóm tắt, diff và một nhận xét có dẫn chứng về nội dung hoặc rủi ro |
| Một clone mới có hành vi lặp lại được | Hướng dẫn thiết lập, kết quả thử hợp lệ và kết quả thử vi phạm, kèm xác minh commit vi phạm có xuất hiện trong lịch sử hay không |
| Có thể truy vết release | Tag, mã commit tương ứng và lập luận cho mức tăng phiên bản |
| Có thể giải thích quyết định | Lý do chọn quy tắc và hook, cách điều tra khi hai clone có hành vi khác nhau và đề xuất cách thực thi quy tắc cho cả nhóm |

## Nộp bài

Gửi bằng chứng đã loại thông tin nhạy cảm, cấu hình do bạn viết và mức gợi ý đã dùng. Nếu bị kẹt, ghi điều đã thử, kết quả mong đợi, kết quả quan sát và giả thuyết hiện tại để mentor review.
