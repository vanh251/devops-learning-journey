# Phase 01 — Version Control

## Chẩn đoán đầu vào · 10–15 phút

Dựa trên kinh nghiệm Git, GitHub và Husky của bạn với các dự án web, hãy trả lời bằng lời của mình trước khi tra cứu. Mỗi câu dùng 2–3 câu ngắn. Ghi phần bạn từng làm, phần còn là giả thuyết và dấu hiệu bạn sẽ kiểm tra. Có thể dùng ví dụ đã loại thông tin nhạy cảm từ dự án React hoặc Next.js.

1. **Git.** Bạn stage một file rồi sửa tiếp chính file đó. Nếu commit ngay, bạn dự đoán nội dung nào vào commit? Bạn sẽ kiểm tra dự đoán bằng cách nào?
2. **Lịch sử.** Một feature branch local và `main` có commit riêng. Trong một tình huống khác, feature branch đã được đồng đội dùng. Bạn cân nhắc merge và rebase thế nào trong hai trường hợp? Bạn sẽ dùng bằng chứng gì để kiểm tra lịch sử sau thao tác?
3. **GitHub.** Kể một PR bạn từng mở hoặc review. Nếu PR hiện thêm file ngoài phạm vi, bạn sẽ kiểm tra những gì trên GitHub và local trước khi yêu cầu sửa?
4. **Husky.** Nêu một hook bạn từng dùng và điều kiện khiến nó chặn commit. Nếu một clone mới cho phép commit lẽ ra phải bị chặn, bạn sẽ kiểm tra gì trước? Bạn sẽ đặt kiểm tra ở đâu nếu cả nhóm cần tuân thủ?

Mang câu trả lời vào buổi review. Nếu bạn dự đoán đúng và chỉ ra được cách kiểm tra cho câu 1–2, hãy chuyển thẳng sang lab. Nếu còn phân vân, đọc phần tương ứng trong mục tài liệu rồi thử lại. Dùng câu 3–4 để xác định điều cần chú ý trong bài tập độc lập.

## Mục tiêu và prerequisites

**Thời lượng dự kiến · 2–3 giờ.** Cần Git, terminal PowerShell hoặc WSL2, và thư mục thử nghiệm ngoài repository học tập. Cần Node.js và npm cho bài Husky. Tài khoản GitHub chỉ cần cho phần PR trên web.

| Mục tiêu | Ưu tiên và mức đích | Kết quả quan sát được |
| --- | --- | --- |
| VC-01 · Giải thích working tree, index, commit và branch | P0 · 3 Application | Dự đoán đúng nội dung commit và dùng diff để kiểm chứng |
| VC-02 · Tích hợp thay đổi trên các nhánh | P0 · 3 Application | Giải thích lựa chọn merge hoặc rebase và xác minh nội dung sau conflict |
| VC-03 · Chuẩn bị thay đổi để review và phát hành | P0 · 3 Application | Trình bày đúng base/head, phạm vi diff và liên kết release tag với commit |
| VC-04 · Kiểm tra hook trên clone mới | P0 · 4 Troubleshooting | Tái hiện hook chặn commit, xác định vì sao hành vi có thể khác giữa các clone và giải thích phạm vi của kiểm tra local |

## Thứ tự học

1. Làm chẩn đoán, rồi ôn working tree, index, commit graph, remotes và merge/rebase theo phần còn thiếu.
2. Làm [lab tích hợp nhánh](../../labs/01-version-control/branch-integration/README.md) để thực hành staged diff và xử lý conflict.
3. Làm [bài tập độc lập về PR, Husky và release tag](../../exercises/01-version-control/reviewable-release.md).
4. Áp dụng vào [dự án xuyên suốt](../../projects/flagship/README.md) khi có baseline. Đề xuất cách đặt tên nhánh, tiêu chí review và cách truy vết bản phát hành. Giải thích lý do dựa trên quy mô nhóm và cách triển khai.

GitHub là môi trường PR của module. GitLab và các branching strategy cho nhóm lớn có thể học sau khi bạn đã giải thích được workflow đang dùng.

## Tài liệu

- Nguồn chính miễn phí cho lịch sử và tích hợp nhánh. [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- Tài liệu chính thức về thời điểm chạy và hành vi của hook. [Git — githooks](https://git-scm.com/docs/githooks)
- Nguồn thực hành bổ sung miễn phí về GitHub PR. [GitHub Skills — Introduction to GitHub](https://github.com/skills/introduction-to-github/)
- Tra cứu khi thiết lập hook hoặc đọc PR. [Husky — Get Started](https://typicode.github.io/husky/get-started.html) · [GitHub Docs — Pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests)

## Hoàn thành và review

- [ ] **VC-01–02.** Nộp kết quả kiểm tra index và commit, sơ đồ hoặc log trước/sau tích hợp, bằng chứng phát hiện conflict và giải thích lựa chọn tích hợp.
- [ ] **VC-03.** Nộp PR hoặc bản mô phỏng có đúng base/head và diff, nhận xét review có căn cứ, cùng bằng chứng tag trỏ đúng commit đã review.
- [ ] **VC-04.** Nộp kết quả hook chặn và cho phép commit trên clone mới, kèm giải thích cách kiểm tra khi hook không chạy và giới hạn của hook local.

Khi review, chọn một câu hỏi để trả lời lại bằng ví dụ của chính bạn. Vì sao một PR có thể chứa thay đổi ngoài dự kiến? Bạn làm cách nào để người khác xác định chính xác commit của một bản phát hành? Dùng [mẫu competency assessment](../../templates/competency-assessment.md) để ghi bằng chứng và mức gợi ý. Sau khi xác minh, ghi kết quả vào [PROGRESS.md](../../PROGRESS.md) và [SKILL-MATRIX.md](../../SKILL-MATRIX.md).
