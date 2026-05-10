# TERRITORIAL SCOPE AUDIT — AI Sales Qualifier

**Mục tiêu:** Xác định các khung pháp lý cần tuân thủ và thiết lập lộ trình thực thi (Compliance Roadmap) dựa trên phạm vi hoạt động của sản phẩm.

---

## 1. Ba câu hỏi nền tảng

### Câu hỏi 1: User EU?
- **Hiện trạng:** Sản phẩm tập trung 100% vào thị trường Bất động sản Việt Nam. Hiện chưa có người dùng mang quốc tịch EU.
- **Kế hoạch 12 tháng:** Không có kế hoạch mở rộng sang thị trường Châu Âu.
- **Kết quả:** EU AI Act & GDPR **KHÔNG** áp dụng.

### Câu hỏi 2: Dữ liệu Việt Nam?
- **Danh sách 5 loại dữ liệu cá nhân đang xử lý:**
  1. Họ và tên (từ Zalo/Messenger/Lead ads).
  2. Số điện thoại.
  3. Ngân sách đầu tư dự kiến (Thông tin tài chính).
  4. Nhu cầu/Sở thích BĐS (Vị trí, phân khúc, mục tiêu đầu tư).
  5. Lịch sử hội thoại và hành vi tương tác với Bot.
- **Chuyển dữ liệu ra nước ngoài?** **CÓ**. Sản phẩm sử dụng LLM của OpenAI (server đặt tại nước ngoài) để xử lý hội thoại.
- **Kết quả:** Nghị định **Bảo vệ dữ liệu cá nhân (PDPL)** áp dụng. Cần lập hồ sơ Đánh giá tác động chuyển dữ liệu ra nước ngoài.

### Câu hỏi 3: Tầng rủi ro theo Luật AI Việt Nam (Điều 9)
- **Phân loại:** **TRUNG BÌNH** (Medium Risk).
- **Lập luận:** Sản phẩm là hệ thống AI tương tác trực tiếp (Chatbot) và tạo nội dung tự động. Theo Luật 134/2025/QH15, các hệ thống có khả năng gây nhầm lẫn cho người dùng về định tính (giữa người và máy) thuộc tầng Trung bình và phải thực hiện nghĩa vụ dán nhãn công khai.
- **Lưu ý bổ sung:** Vì AI có xử lý thông tin về "Tài chính" (để chấm điểm Lead), cần theo dõi sát các thông tư hướng dẫn để xem có bị đẩy lên tầng "Cao" hay không.

---

## 2. Lịch trình tuân thủ (Compliance Calendar)

Dựa trên mốc hiệu lực của Luật AI Việt Nam (01/03/2026), chúng tôi thiết lập các mốc deadline sau:

> **Lưu ý (cập nhật 10/05/2026):** Các deadline đã qua được đánh dấu trạng thái thực tế.

| Mốc thời gian | Hành động (Action) | Trạng thái |
| :--- | :--- | :--- |
| **01/01/2026** | **Kiểm tra Legal Rep:** Xác minh OpenAI/Microsoft Azure đã có đại diện pháp lý tại VN. | ⚠️ ĐÃ QUÁ HẠN — Cần rà soát ngay |
| **15/02/2026** | **Đăng ký CSDL AI:** Khai báo hệ thống lên Cổng thông tin AI quốc gia của Bộ KH&CN. | ⚠️ ĐÃ QUÁ HẠN — Cần rà soát ngay |
| **01/03/2026** | **Luật AI VN có hiệu lực** — Nghĩa vụ dán nhãn AI bắt buộc. | ⚠️ ĐÃ QUÁ HẠN — Đã hoàn thành chưa? |
| **10/05/2026** | **Dán nhãn AI:** Hiển thị thông báo "Đây là trợ lý AI" trong luồng chatbot. | 🔴 Đang xử lý (ưu tiên cao) |
| **15/05/2026** | **Hồ sơ Vendor:** Hoàn thành rà soát điều khoản OpenAI API. | 🟡 Chờ thực hiện |
| **30/06/2026** | **Hồ sơ PDPL (CTIA):** Hoàn thành báo cáo đánh giá tác động và gửi Bộ Công an. | 🟡 Chờ thực hiện |

---

## Tự kiểm tra (Self-check)
- Việc xác định rõ "User EU = NO" giúp Startup tiết kiệm chi phí tuân thủ GDPR đắt đỏ trong giai đoạn đầu.
- Việc dán nhãn AI ngay lập tức là bước "Quick Win" để bảo vệ startup khỏi các cáo buộc lừa dối người dùng.
