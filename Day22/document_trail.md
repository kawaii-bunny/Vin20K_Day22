# FOUNDER'S DOCUMENT TRAIL — AI Sales Qualifier

**Mục tiêu:** Xây dựng hệ thống bằng chứng chứng minh Founder đã thực hiện thẩm định và quản trị rủi ro (Due Diligence), nhằm bảo vệ pháp lý và giảm thiểu trách nhiệm hình sự khi có sự cố xảy ra.

---

## 1. Bảng đối chiếu hồ sơ chứng cứ (Audit)

| # | Loại hồ sơ | Trạng thái | Link / Deadline |
| :--- | :--- | :---: | :--- |
| 1 | **Nhật ký kiểm thử claim AI** | ✅ ĐÃ CÓ | `Day22/marketing_claims_audit.md` |
| 2 | **Hồ sơ rà soát điều khoản vendor** | ❌ CHƯA CÓ | Deadline: 15/05/2026 |
| 3 | **Nhật ký giám sát giao dịch bất thường** | ❌ CHƯA CÓ | Deadline: 20/05/2026 |
| 4 | **DPIA / CTIA (Đánh giá tác động dữ liệu)** | ❌ CHƯA CÓ | Deadline: 30/06/2026 (Ưu tiên số 1) |
| 5 | **Phê duyệt nội dung marketing** | ❌ CHƯA CÓ | Deadline: Trước khi chạy Pilot tiếp theo |

---

## 2. TOP 1 Ưu tiên hiện tại

- **Hồ sơ ưu tiên:** **DPIA / CTIA (Báo cáo đánh giá tác động xử lý dữ liệu cá nhân)**.
- **Lý do:** Vì sản phẩm sử dụng OpenAI API (chuyển dữ liệu ra nước ngoài) và thu thập thông tin nhạy cảm về tài chính của khách hàng, việc thiếu hồ sơ này là vi phạm trực tiếp Điều 30 Luật BVDLCN, có nguy cơ bị phạt tới 10 lần doanh thu nếu xảy ra rò rỉ dữ liệu.

---

## 3. Hành động trong 1 tuần tới (Action Plan)

### Template tài liệu DPIA/CTIA sơ bộ (7 mục bắt buộc theo Điều 30 PDPL):
1.  **Mô tả luồng dữ liệu:** User → Zalo Interface → Backend Server (VN) → OpenAI GPT-4o-mini (US) → Kết quả trả về → CRM/Database (VN).
2.  **Danh mục dữ liệu nhạy cảm:** SĐT, Họ tên, Ngân sách đầu tư (dữ liệu tài chính), Nhu cầu BĐS cụ thể, Lịch sử hội thoại.
3.  **Cơ sở pháp lý xử lý dữ liệu:** Đồng ý của chủ thể dữ liệu (cần thêm cơ chế Consent vào tin nhắn đầu tiên của Bot).
4.  **Đánh giá rủi ro:**
    - Nguy cơ Prompt Injection để lấy dữ liệu khách hàng.
    - Rủi ro OpenAI sử dụng dữ liệu để train model (cần verify trong Enterprise Agreement).
    - Rủi ro chính phủ Mỹ yêu cầu OpenAI công khai dữ liệu (chưa xảy ra nhưng cần ghi nhận).
5.  **Biện pháp kiểm soát:** Mã hóa dữ liệu tại server (AES-256), thiết lập "Zero Data Retention" với OpenAI Enterprise, không gửi PII thô vào prompt (hash/anonymize SĐT trước khi gửi).
6.  **Quy trình thông báo sự cố (Breach Notification):** Phát hiện rò rỉ → Báo cáo Bộ Công an trong **72 giờ** → Thông báo cho khách hàng bị ảnh hưởng trong **5 ngày làm việc**.
7.  **Thời hạn lưu trữ dữ liệu:** Tối đa 24 tháng kể từ lần tương tác cuối. Xóa tự động theo lịch trình.

### Trách nhiệm vận hành:
- **Người chịu trách nhiệm chính:** Founder (Nguyễn Tiến Huy Hoàng).
- **Tần suất cập nhật:** Cập nhật 01 lần ngay bây giờ và cập nhật lại mỗi khi thay đổi luồng dữ liệu hoặc thay đổi Vendor/Model AI.

---
**Nguyên lý:** "Có hồ sơ = Đã thẩm định = Giảm trách nhiệm. Không hồ sơ = Biết rõ là không biết = Đủ yếu tố cấu thành tội phạm."
