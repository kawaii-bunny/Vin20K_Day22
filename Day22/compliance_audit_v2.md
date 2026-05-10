# AI COMPLIANCE AUDIT V2 — AI Sales Qualifier

**Người thực hiện:** AI Compliance Officer (Antigravity)
**Đối tượng:** Hệ thống AI Sales Qualifier (BĐS Cao cấp)
**Ngày rà soát:** 08/05/2026

---

**Thang mức độ nghiêm trọng:**
- 🔴 **CRITICAL** — Có nguy cơ bị khởi tố hình sự hoặc phạt > 10% doanh thu. Sửa ngay.
- 🟠 **HIGH** — Phạt hành chính nặng hoặc ảnh hưởng uy tín nghiêm trọng. Sửa trong 1 tuần.
- 🟡 **MEDIUM** — Rủi ro tiềm ẩn, cần sửa trước khi scale. Sửa trong 1 tháng.

---

## DANH SÁCH VI PHẠM TIỀM NĂNG (9 VI PHẠM)

### VI PHẠM 1: Quảng cáo gian dối về hiệu quả số liệu — 🔴 CRITICAL
- **Luật áp dụng:** Bộ luật Hình sự (BLHS)
- **Điều:** Điều 198 (Tội quảng cáo gian dối)
- **Bằng chứng trong sản phẩm:** "Loại bỏ 70% lead rác bằng AI sàng lọc trên Zalo."
- **Pattern khớp với:** Vụ kẹo Kera 11/2025 (Thổi phồng 28% chất xơ trong khi thực tế chỉ có 0.9%).
- **Hành động sửa:** 
    1. Gỡ bỏ con số "70%" trong mọi tài liệu marketing.
    2. Thay bằng cụm từ định tính: "Giảm đáng kể tỷ lệ lead ảo".
    3. Cập nhật nhật ký kiểm thử thực tế (Pilot 55%) để làm bằng chứng đối trọng.
- **Deadline:** Hoàn thành trong 24h.

### VI PHẠM 2: Khẳng định AI vượt trội hơn con người (Tạo kỳ vọng sai lệch) — 🟠 HIGH
- **Luật áp dụng:** BLHS / Luật Cạnh tranh
- **Điều:** Điều 198 (Quảng cáo gian dối về chất lượng dịch vụ)
- **Bằng chứng trong sản phẩm:** "Khai thác thông tin nhạy cảm hiệu quả hơn cả con người."
- **Pattern khớp với:** Vụ kẹo Kera (Quảng cáo 1 viên kẹo bằng 1 đĩa rau).
- **Hành động sửa:** 
    1. Sửa thành: "Hỗ trợ thu thập thông tin nhu cầu tự động 24/7".
    2. Nhấn mạnh vào việc giảm tải công việc lặp lại thay vì thay thế năng lực con người.
    3. Thêm tuyên bố miễn trừ trách nhiệm (Disclaimer) ở cuối bài pitch.
- **Deadline:** Hoàn thành trong 48h.

### VI PHẠM 3: Chuyển dữ liệu cá nhân ra nước ngoài trái quy định — 🔴 CRITICAL
- **Luật áp dụng:** Luật BVDLCN (PDPL - Nghị định 13)
- **Điều:** Điều 30 (Chuyển dữ liệu cá nhân ra nước ngoài)
- **Bằng chứng trong sản phẩm:** Sử dụng OpenAI API (server tại Mỹ) để xử lý họ tên, SĐT và thông tin tài chính của khách hàng Việt Nam.
- **Pattern khớp với:** Vụ rò rỉ dữ liệu CIC 9/2025 (Phạt 10x doanh thu do chuyển dữ liệu nhạy cảm mà không báo cáo).
- **Hành động sửa:** 
    1. Lập hồ sơ Đánh giá tác động chuyển dữ liệu ra nước ngoài (CTIA).
    2. Gửi báo cáo cho Cục An ninh mạng (Bộ Công an).
    3. Kiểm tra điều khoản bảo mật dữ liệu của OpenAI Enterprise.
- **Deadline:** Trước 30/06/2026.

### VI PHẠM 4: Thiếu nhãn nhận diện AI (Tính minh bạch) — 🔴 CRITICAL
- **Luật áp dụng:** Luật AI Việt Nam
- **Điều:** Điều 9 (Nghĩa vụ của AI tầng Trung bình)
- **Bằng chứng trong sản phẩm:** Chatbot tương tác 1-1 trên Zalo không có câu thông báo "Đây là trợ lý AI".
- **Pattern khớp với:** Quy định quản trị chatbot toàn cầu (EU AI Act).
- **Hành động sửa:** 
    1. Thêm câu chào mặc định: "Xin chào, tôi là trợ lý AI của [Tên môi giới]..."
    2. Dán nhãn "AI Generated" cho các đoạn tóm tắt nhu cầu gửi cho Sales.
    3. Thông báo cho Bộ KH&CN qua cổng AI quốc gia.
- **Deadline:** ~~01/03/2026~~ → **⚠️ ĐÃ QUÁ HẠN** — Xử lý ngay hôm nay (10/05/2026).

### VI PHẠM 5: Rủi ro Vendor không có đại diện pháp lý tại VN — 🟠 HIGH
- **Luật áp dụng:** Luật AI Việt Nam / Luật Doanh nghiệp
- **Điều:** Quy định về Vendor công nghệ nước ngoài cung cấp dịch vụ tại VN.
- **Bằng chứng trong sản phẩm:** Phụ thuộc hoàn toàn vào OpenAI/Azure.
- **Pattern khớp với:** Vụ Mr Pips (Rủi ro khi Vendor nước ngoài bị chặn hoặc không chịu trách nhiệm pháp lý tại VN).
- **Hành động sửa:** 
    1. Rà soát lại hợp đồng với OpenAI.
    2. Tìm kiếm phương án Fallback dùng các Model trong nước hoặc Open-source (Llama) cài đặt trên server nội địa.
    3. Yêu cầu Vendor cung cấp cam kết tuân thủ luật pháp VN.
- **Deadline:** ~~01/01/2026~~ → **⚠️ ĐÃ QUÁ HẠN** — Cần xác minh kết quả ngay và cập nhật trạng thái.

### VI PHẠM 6: Thu thập dữ liệu tài chính không có thông báo mục đích — 🟠 HIGH
- **Luật áp dụng:** PDPL (Nghị định 13)
- **Điều:** Điều 8 (Nguyên tắc thu thập dữ liệu)
- **Bằng chứng trong sản phẩm:** AI hỏi về "Ngân sách đầu tư 30-50 tỷ" ngay khi bắt đầu hội thoại mà không có Privacy Policy.
- **Pattern khớp với:** Các vụ kiện về thu thập dữ liệu trái phép tại EU.
- **Hành động sửa:** 
    1. Xây dựng Privacy Policy (Chính sách bảo mật) ngắn gọn.
    2. Gửi link chính sách cho khách hàng ngay trong tin nhắn đầu tiên của Bot.
    3. Chỉ thu thập dữ liệu tối thiểu cần thiết để phân loại.
- **Deadline:** Hoàn thành trong 1 tuần.

### VI PHẠM 7: Thiếu quy trình phê duyệt nội dung Marketing (Founder Risk) — 🔴 CRITICAL
- **Luật áp dụng:** BLHS
- **Điều:** Điều 198 (Trách nhiệm liên đới của người đại diện pháp luật)
- **Bằng chứng trong sản phẩm:** Founder trực tiếp viết và đăng Twitter Pitch có chứa các thông số chưa kiểm chứng.
- **Pattern khớp với:** Vụ KOLs đi tù trong vụ kẹo Kera (Founder ký duyệt/đăng bài chịu trách nhiệm hình sự trực tiếp).
- **Hành động sửa:** 
    1. Thiết lập Ritual: "Rà soát pháp lý trước khi Publish".
    2. Tạo file Log phê duyệt cho mọi chiến dịch livestream/marketing.
    3. Thuê luật sư cố vấn kiểm tra các từ khóa "nhạy cảm".
- **Deadline:** Ngay lập tức.

### VI PHẠM 8: Thiếu cơ chế thu thập Consent hợp lệ — 🟠 HIGH
- **Luật áp dụng:** PDPL (Nghị định 13)
- **Điều:** Điều 9 (Nguyên tắc đồng ý — Consent phải chủ động, rõ ràng, có thể rút lại)
- **Bằng chứng trong sản phẩm:** Bot bắt đầu thu thập thông tin ngay khi khách hàng nhắn tin mà không có bước xác nhận đồng ý xử lý dữ liệu.
- **Pattern khớp với:** Hàng loạt vụ phạt GDPR tại EU khi thu thập dữ liệu không có Consent rõ ràng.
- **Hành động sửa:**
    1. Thêm tin nhắn Consent vào đầu luồng chatbot: *"Để hỗ trợ tư vấn BĐS, tôi cần thu thập một số thông tin cơ bản. Bạn có đồng ý không? [Có / Không]"*
    2. Chỉ tiếp tục thu thập dữ liệu khi khách hàng trả lời "Có".
    3. Lưu log timestamp consent của từng khách hàng làm bằng chứng pháp lý.
- **Deadline:** Hoàn thành trong 1 tuần (17/05/2026).

### VI PHẠM 9: Thiếu quy trình thông báo sự cố rò rỉ dữ liệu (Breach Notification) — 🟠 HIGH
- **Luật áp dụng:** PDPL (Nghị định 13)
- **Điều:** Điều 23 (Nghĩa vụ thông báo vi phạm bảo mật dữ liệu trong 72 giờ)
- **Bằng chứng trong sản phẩm:** Hiện chưa có SOP (Standard Operating Procedure) khi xảy ra rò rỉ dữ liệu, không có kênh cảnh báo tự động.
- **Pattern khớp với:** Vụ rò rỉ dữ liệu CIC 9/2025 — Bị phạt nặng một phần do phát hiện muộn và không thông báo đúng hạn.
- **Hành động sửa:**
    1. Soạn SOP Breach Notification: Phát hiện → Cô lập → Đánh giá phạm vi → Báo Bộ Công an (72h) → Thông báo khách hàng (5 ngày làm việc).
    2. Thiết lập monitoring cơ bản trên server để phát hiện truy cập bất thường.
    3. Chỉ định 1 người (Founder) là DPO (Data Protection Officer) tạm thời.
- **Deadline:** Soạn SOP trong 2 tuần (24/05/2026).

---

## TỔNG KẾT ƯU TIÊN THEO NHÓM

### Làm ngay hôm nay (10/05/2026) — CRITICAL & Quá hạn:
1. 🔴 **Thêm câu chào "Tôi là AI"** (Vi phạm 4): Luật đã có hiệu lực từ 01/03/2026 — đang vi phạm.
2. 🔴 **Sửa Claim 70%** trong mọi tài liệu (Vi phạm 1): Tránh tội quảng cáo gian dối.
3. 🔴 **Thiết lập Log phê duyệt marketing** (Vi phạm 7): Bảo hiểm hình sự cho Founder.

### Trong tuần này (trước 17/05/2026) — HIGH:
4. 🟠 **Xây dựng Privacy Policy + Consent flow** (Vi phạm 6 + 8): Tránh phạt PDPL.
5. 🟠 **Sửa Claim "Hơn con người"** (Vi phạm 2): Giữ uy tín với khách hàng.
6. 🟠 **Xác minh tư cách pháp lý OpenAI** (Vi phạm 5): Đã quá hạn 01/01/2026 — cần update trạng thái.

### Trong tháng này (trước 30/05/2026) — HIGH:
7. 🟠 **Soạn SOP Breach Notification** (Vi phạm 9): Bắt buộc theo PDPL Điều 23.
8. 🟠 **Hoàn thành hồ sơ DPIA/CTIA** (Vi phạm 3): Deadline 30/06/2026 nhưng cần bắt đầu ngay.
