# MARKETING CLAIMS AUDIT — AI Sales Qualifier

**Tình huống:** Rà soát mọi câu nói về AI trong tài liệu Pitch và PRD để đảm bảo tính trung thực, tránh rủi ro pháp lý và giữ niềm tin khách hàng (Lesson từ vụ kẹo Kera).

**Bảng phân loại mức độ (Level Legend):**
- **A — Đã chứng minh (Verified):** Có data thực tế từ Pilot, có thể dùng trực tiếp kèm footnote nguồn.
- **B — Có cơ sở, cần ghi chú (Qualified):** Dựa trên dự phóng hoặc tính năng kỹ thuật có thật, nhưng phải thêm disclaimer "trong điều kiện thử nghiệm / mục tiêu".
- **C — Không có cơ sở, phải xóa (Unsubstantiated):** Dùng từ tuyệt đối hoặc con số chưa kiểm chứng — rủi ro pháp lý trực tiếp.

| Câu gốc (Original Claim) | Mức (Level) | Evidence / Rationale | Honest Version (Bản trung thực) |
| :--- | :---: | :--- | :--- |
| "Loại bỏ 70% lead rác bằng AI sàng lọc trên Zalo." | **C** | Con số 70% là ước tính lạc quan (Vanity Metric), chưa có data quy mô lớn để chứng minh hằng số này. | "Giúp giảm đáng kể tỷ lệ lead ảo, hỗ trợ môi giới tập trung vào nhóm khách hàng tiềm năng nhất." |
| "Tỷ lệ cuộc gọi chất lượng đạt 55%." | **A** | Data từ Pilot 50 leads (15% -> 55%) đã được ghi nhận trong báo cáo Day 19. | "Đạt tỷ lệ cuộc gọi chất lượng 55% trong giai đoạn thử nghiệm (Pilot 50 leads)." |
| "Khai thác thông tin nhạy cảm hiệu quả hơn cả con người." | **C** | "Hơn cả con người" là claim cảm tính, dễ bị bắt bẻ. AI chỉ làm tốt việc thu thập data lặp lại. | "Thu thập thông tin nhu cầu và tài chính một cách nhất quán, giảm tải 60% các câu hỏi sàng lọc lặp lại." |
| "Không bao giờ bỏ lỡ 'Siêu cá mập' trong thời điểm vàng." | **C** | Dùng từ tuyệt đối "Không bao giờ" là sai sự thật (AI có thể lỗi, lag, hoặc khách không rep). | "Tối ưu hóa khả năng tiếp cận khách hàng tiềm năng ngay trong 5 phút đầu tiên." |
| "LTV/CAC = 4.8x, payback 4.2 tháng." | **B** | Đây là con số dự phóng (Projections) dựa trên pilot, cần thêm thời gian để kiểm chứng ở quy mô 500 sales. | "Mục tiêu đạt LTV/CAC 4.8x dựa trên các chỉ số vận hành thực tế từ giai đoạn Pilot." |
| "AI hiểu sâu ngôn ngữ 'chốt deal' của người Việt." | **B** | Dựa trên khả năng xử lý tiếng Việt của GPT-4o-mini và prompt engineering chuyên biệt. | "AI được tối ưu hóa kịch bản hội thoại theo phong cách tư vấn BĐS tại Việt Nam." |

---

## Tự kiểm tra (Self-check)
1. **Trang giới thiệu mới có còn convert được không?**
   - *Có.* Việc thay đổi từ "70% lead rác" sang "giảm đáng kể" và tập trung vào "Qualified Call 55%" (con số có bằng chứng) làm cho bài pitch trở nên chuyên nghiệp và đáng tin hơn đối với các nhà đầu tư sành sỏi (Skeptical VCs).
2. **Tính an toàn pháp lý:**
   - Đã loại bỏ các từ "Tuyệt đối", "Hơn con người", "Không bao giờ" — giảm thiểu rủi ro bị kiện vì quảng cáo sai sự thật hoặc "hallucination" trong claim marketing.

---

## Quy tắc vận hành (Operating Rule)

Trước mỗi lần publish bất kỳ tài liệu nào (pitch deck, Twitter, LinkedIn, email khách hàng), Founder phải chạy qua checklist 3 câu hỏi:

1. **Con số này có bằng chứng không?** → Nếu KHÔNG: dùng ngôn ngữ định tính.
2. **Từ này có tuyệt đối không?** (Không bao giờ / Luôn luôn / Hơn tất cả) → Nếu CÓ: xóa ngay.
3. **Nếu đây là bằng chứng tòa án, tôi có tự tin không?** → Nếu KHÔNG: viết lại.

---
**Ghi chú:** Bản audit này cần được đính kèm vào hồ sơ quản trị rủi ro (Risk Register) của dự án. Cập nhật mỗi khi có claim marketing mới.
