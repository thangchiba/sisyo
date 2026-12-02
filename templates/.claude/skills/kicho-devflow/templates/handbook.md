Quy trình chung cho **mọi dự án** của công ty. Mỗi dự án có một trang trong 🏦 Projects; anh đọc được trên mọi máy và điện thoại. Tài liệu kỹ thuật chi tiết cho agent vẫn ở `docs/` trong repo.

## Anh cần đọc gì

- **Trang sprint** (🏃 Sprint, xem theo timeline; các sprint hiện trong cây trang): mỗi sprint là một lần phát hành. Trang sprint ghi ngắn: đã làm gì, đã quyết gì, vài ảnh, test theo cụm, số đo, sprint sau làm gì.
- **Trang yêu cầu** (nằm trong sprint, tên `R6 · …`): khi agent cần anh quyết. Thẻ anh đã trả lời giữ nguyên, chỉ thêm trạng thái và link.
- **Trang kết quả** (nằm trong yêu cầu, tên `R6 · Kết quả 1`): mỗi vòng một trang: đã chốt, đã làm, câu hỏi tiếp theo (nếu có thì anh trả lời ngay trên trang đó).
- **📚 Tài liệu dự án**, 4 trang ngắn: 🧭 Kiến trúc hệ thống (luồng đi, vì sao chọn), 🗄️ Cơ sở dữ liệu (mỗi bảng một dòng), 🧪 Cụm chức năng & test (test từng cụm, số case đạt), 📈 Số đo & cải tiến (trước → sau).

Anh không cần theo dõi tiến độ từng việc của agent.

## Vòng đời một yêu cầu

1. **Gửi**: anh nhắn trong Claude Code, hoặc tự viết một trang trong 📥 Yêu cầu.
2. **Xác nhận** 🟡: agent tự quyết gom thành một R hay không và đặt vào sprint nào. Trang R có các thẻ: hiện có gì, đề xuất, và chỉ những câu hỏi cần anh quyết (⭐ là phương án agent khuyên). Việc nhỏ (sửa một dòng, câu hỏi) thì làm luôn, ghi vào tổng kết sprint.
3. **Duyệt**: anh trả lời trên trang hoặc ngay trong chat.
4. **Triển khai** 🔨 → **kiểm thử** 🧪: agent mở trang `R6 · Kết quả 1` (đã chốt), sửa cụm nào test lại cụm đó.
5. **Phát hành** ✅: chạy toàn bộ test trước khi lên production hoặc store, backup, deploy, điền trang kết quả (đã làm, câu hỏi tiếp theo), ghi 🚀 Phát hành, viết tổng kết sprint.

## Ba chế độ

- **Duyệt trước** (mặc định): chờ anh duyệt rồi mới làm.
- **Duyệt nhanh**: mục không có câu hỏi thì làm luôn, mục có câu hỏi thì chờ. Anh nói "duyệt nhanh". Trang anh tự viết mặc định là chế độ này.
- **Làm luôn**: anh nói "làm luôn" hoặc "bận"; agent vẫn ghi lại các lựa chọn đã dùng.

## Trả lời trên thẻ

- Chọn phương án là đồng ý; muốn khác thì ghi vào "Khác". Nút **Đồng ý / Đồng ý, có sửa / Để sau / Bỏ** và ô ghi chú khi cần.
- Cuối trang chọn cách duyệt (tất cả / chỉ mục đã đồng ý / duyệt nhanh), rồi nhắn agent.

## Agent tự nhớ

Quyết định của anh được lưu vào bộ nhớ chung của các agent (cùng với doraemon); agent tra lại trước khi hỏi, nên không hỏi lại điều anh đã quyết.
