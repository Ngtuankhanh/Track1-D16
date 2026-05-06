# Day 16 Submission: TynaAI
**Team:** TynaAI  
**Members:** Nguyễn Tuấn Khanh (Fullstack Developer & AI Engineer)

---

## 1. Idea Reframed
**Original idea:**
> Một nền tảng quản lý rủi ro danh mục đầu tư có ứng dụng AI.

**Reframed as a product opportunity:**
> TynaAI giải quyết khoảng trống giữa các công cụ tài chính chuyên nghiệp phức tạp và các ứng dụng theo dõi danh mục cá nhân quá đơn giản. Chúng tôi xây dựng một **AI Investment Coach** tập trung vào việc bình dân hóa quản trị rủi ro định lượng, sử dụng các chỉ số nâng cao như **Correlation Distance** để thay thế cho các phương pháp truyền thống. Sản phẩm giúp nhà đầu tư cá nhân duy trì sự tỉnh táo thông qua các kịch bản mô phỏng thực tế (Scenario Simulation).

---

## 2. Customer / Segment Card
**Segment name:** Sinh viên Tài chính (đang học CFA Level 1) và Nhà đầu tư cá nhân theo trường phái định lượng.
**Operational context:** Quản lý danh mục đầu tư thực tế hoặc giả lập, cần tính toán rủi ro thường xuyên.
**Recurring workflow:** Theo dõi biến động, tính toán Sharpe ratio, Beta, CAPM để tái cấu trúc danh mục.
**Pain moment:** Hoang mang khi thị trường biến động mạnh vì không giải thích được sự thay đổi tương quan giữa các tài sản.
- **Why now:** Sự bùng nổ của nhà đầu tư cá nhân tại Việt Nam và sự sẵn có của công nghệ AI để xử lý dữ liệu định lượng.
**Access path:** Cộng đồng sinh viên FPT University, các nhóm ôn thi CFA và mạng lưới AI Thực Chiến.

**One-sentence description:**
> Những nhà đầu tư trẻ cần một "huấn luyện viên" AI để giải mã rủi ro danh mục bằng toán học tài chính thay vì dựa vào cảm giác.

---

## 3. Need Map (2-3 needs)
### Need #1 (Priority)
**Statement (JTBD):** When **thị trường xảy ra biến động cực đoan**, I want **mô phỏng lại danh mục qua các giai đoạn lịch sử tương tự (như COVID-19)**, so I can **hiểu rõ mức lỗ tối đa và duy trì kỷ luật đầu tư**.
**Current workaround:** Tự tra cứu dữ liệu lịch sử và ước lượng thủ công bằng Excel.
**Pain signal:** Mất doanh thu/cơ hội do quyết định cảm tính khi hoảng loạn; stress vận hành khi tính toán sai tương quan.
- **Evidence / proxy evidence:** Việc người dùng yêu cầu thay đổi ADN formula sang Correlation Distance để đảm bảo tính học thuật trong quản trị rủi ro.
- **Why underserved:** Các app hiện nay chủ yếu báo cáo lãi/lỗ quá khứ, không tập trung vào mô phỏng rủi ro tương lai.

### Need #2
**Statement (JTBD):** When **đánh giá hiệu quả đầu tư định kỳ**, I want **các báo cáo phân tích tự động bằng ngôn ngữ tự nhiên về Sharpe, Beta, Treynor**, so I can **hiểu nhanh vấn đề mà không cần xử lý các bảng tính phức tạp**.
**Current workaround:** Đọc các báo cáo phân tích chung chung từ công ty chứng khoán.
**Pain signal:** Tín hiệu yếu (FOMO AI) dẫn đến việc không hiểu rõ bản chất rủi ro của chính danh mục mình sở hữu.
- **Evidence / proxy evidence:** Triết lý thiết kế functional minimalism ưu tiên dữ liệu thực thi thay vì giao diện trang trí.
- **Why underserved:** Dashboard hiện tại thường quá rườm rà (redundant cards) nhưng thiếu chiều sâu narrative về rủi ro.

---

## 4. Strategy Statement
* **For** nhà đầu tư cá nhân và sinh viên tài chính
* **who struggle with** việc hiểu và quản trị rủi ro định lượng một cách trực quan
* **our product helps them** xây dựng danh mục đầu tư bền vững và có căn cứ khoa học
* **through** hệ thống AI Investment Coach cung cấp mô phỏng kịch bản và báo cáo rủi ro tự động
* **unlike** các nền tảng theo dõi danh mục tĩnh hoặc terminal chuyên nghiệp đắt đỏ
* **because we can leverage** mô hình Correlation Distance độc đáo và thiết kế tối giản tập trung tối đa vào dữ liệu.

---

## 5. Moat Hypothesis
**Moat mechanism:** Domain-learning flywheel
**If we deploy 50 times in the same vertical, the following improve:**
1. **Financial Narrative Accuracy:** Khả năng giải thích các chỉ số rủi ro sang ngôn ngữ dễ hiểu chính xác hơn.
2. **Scenario Correlation Library:** Kho dữ liệu về tương quan tài sản trong các cuộc khủng hoảng dày lên.
3. **Workflow Embedding:** Khi người dùng tin tưởng mô phỏng rủi ro của TynaAI, chi phí chuyển đổi sẽ rất cao.

**Why competitors cannot easily replicate this:**
> Sự kết hợp giữa kiến thức chuyên sâu CFA Level 1 và hệ thống multi-agent để giải quyết bài toán rủi ro là rào cản lớn về cả domain kiến thức và kỹ thuật AI.

---

## 6. Initial TAM/SAM/SOM view
| Layer | Estimate | Key assumptions | Confidence |
| :--- | :--- | :--- | :--- |
| **TAM** | $50B+ | Tổng thị trường phần mềm quản lý tài sản toàn cầu. | low |
| **SAM** | $50M - $100M | Thị trường công cụ phân tích cho nhà đầu tư định lượng tại Đông Nam Á. | med |
| **SOM** | 20k - 50k users | Sinh viên kinh tế và thí sinh CFA tại Việt Nam trong 12-24 tháng. | high |

**Top 3 unknowns requiring further research:**
1. Mức độ sẵn sàng chi trả của sinh viên cho một công cụ hỗ trợ học thuật chuyên sâu.
2. Chi phí duy trì dữ liệu real-time từ thị trường chứng khoán cho MVP.
3. Khả năng scale-up mô hình Correlation Distance với các nhóm tài sản phi truyền thống.

**Judgment:**
- [x] Worth pursuing now

---

## 7. Positioning Note (2 sentences)
**What we are:**
> Một AI Investment Coach chuyên biệt về quản trị rủi ro định lượng, giúp người dùng "thấy" được rủi ro qua các kịch bản mô phỏng.

**What we are not / not yet:**
> Chúng tôi không phải là một sàn giao dịch hay một công cụ "phím hàng" dựa trên tin đồn.

---

## 8. Self-assessment before Day 17
**Mắt xích yếu nhất:** Market Size (Cần thẩm định kỹ quy mô ngách đầu tư định lượng tại Việt Nam).
**Open questions cho Day 17:**
1. Cách cấu trúc PRD cho hệ thống Multi-agent trong tài chính?
2. Các giả định kỹ thuật quan trọng nhất khi triển khai Correlation Distance ở quy mô lớn?
3. Cách thiết kế MVP để validate nhanh mức độ sẵn sàng chi trả của người dùng?