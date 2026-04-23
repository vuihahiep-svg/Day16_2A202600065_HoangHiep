# Day 16 Submission — Team AI-EduQuest

## 0. Team Information
* **Lead:** Hoàng Hiệp - 2A202600065
* **Role:** Software Engineer & Product Lead
* **Focus:** AI-Native Educational Gaming

---

## 1. Idea Reframed
**Original idea:** Phát triển game giáo dục tương tác, hướng dẫn AI cho trẻ để giúp trẻ tự tin và tìm được mục tiêu tốt hơn trong cuộc sống.

**Reframed Opportunity:** Trong kỷ nguyên AI, rào cản lớn nhất không phải là "không biết code" mà là "không biết cách đặt đề bài cho AI". Hiện tại, các giải pháp STEM cho trẻ em đang bị kẹt giữa hai thái cực: quá đơn giản (như Scratch) hoặc quá phức tạp (lập trình Python thuần túy). Chúng tôi tạo ra một **AI-Native Sandbox**, nơi AI không phải là môn học mà là công cụ cốt lõi để trẻ giải quyết các thử thách trong game, từ đó hình thành tư duy hệ thống và kỹ năng cộng tác người-máy.

---

## 2. Customer / Segment Card
* **Segment name:** Học sinh Trung học cơ sở (11–15 tuổi) tại các đô thị lớn.
* **Context:** Trẻ dành 5-10 tiếng/tuần cho các game sandbox (Roblox, Minecraft) nhưng bắt đầu cảm thấy các game này thiếu chiều sâu kỹ thuật thực tế.
* **Recurring workflow:** Chơi game, xem tutorial trên YouTube, cố gắng "mod" hoặc sáng tạo nội dung trong game.
* **Pain moment:** Trẻ muốn tạo ra các thực thể (NPC) có hành vi phức tạp nhưng bị giới hạn bởi logic lập trình truyền thống "if-then" khô khan.
* **Access path:** Kênh YouTube giáo dục công nghệ, CLB STEM tại các trường tư thục, và cộng đồng phụ huynh quan tâm đến "AI Literacy".

> **One-sentence description:** Nhóm học sinh trung học yêu thích game sandbox, muốn tự tay xây dựng thế giới thông minh nhưng đang bị cản trở bởi rào cản kỹ thuật của lập trình truyền thống.

---

## 3. Need Map (Priority Need)
* **Statement (JTBD):** **When** tôi muốn tạo ra một thế giới game sinh động, **I want** được huấn luyện và điều khiển các nhân vật bằng ngôn ngữ tự nhiên hoặc logic AI đơn giản, **so I can** hiện thực hóa ý tưởng phức tạp mà không cần học code chuyên sâu trong nhiều năm.
* **Current workaround:** Sử dụng các plugin/script có sẵn (thụ động) hoặc tham gia các khóa học lập trình truyền thống (dễ nản).
* **Pain signal:** Tỷ lệ bỏ cuộc cao ở các khóa học code thuần túy; trẻ cảm thấy kiến thức học được không áp dụng được vào trò chơi yêu thích.
* **Why underserved:** Các sản phẩm giáo dục hiện tại chú trọng vào "dạy AI là gì" (Theory) thay vì "dùng AI để làm gì" (Utility/Play).

---

## 4. Strategy Statement
* **For** học sinh trung học cơ sở tại đô thị
* **who struggle with** việc tiếp cận các khái niệm AI khô khan và khó ứng dụng thực tế,
* **our product helps them** làm chủ tư duy AI và kỹ năng prompt engineering
* **through** một trò chơi nhập vai sandbox nơi "AI Companion" là cộng sự giải đố chính,
* **unlike** các khóa học video thụ động hoặc nền tảng kéo thả đơn thuần,
* **because we can leverage** nền tảng kỹ thuật backend vững chắc từ ngành game quy mô lớn và kinh nghiệm thực chiến trong việc đào tạo lập trình cho học sinh.

---

## 5. Moat Hypothesis (Lợi thế bền vững)
**Mechanism:** Domain-learning flywheel.

1.  **Pedagogical Data:** Khi càng nhiều trẻ em tham gia huấn luyện AI trong game, hệ thống sẽ thu thập được tập dữ liệu khổng lồ về cách trẻ em tư duy và đặt câu hỏi. 
2.  **Product Advantage:** Dữ liệu này cho phép chúng tôi tinh chỉnh các mô hình gợi ý (scaffolding) cá nhân hóa, giúp trẻ vượt qua "điểm nghẽn" logic nhanh hơn bất kỳ đối thủ nào chỉ làm nội dung tĩnh.
3.  **Community Moat:** Những "AI Agent" do học sinh tự huấn luyện và chia sẻ sẽ tạo thành một thư viện nội dung độc quyền, tạo rào cản rút lui (switching cost) cực lớn cho người dùng.

---

## 6. Initial Market Sizing (TAM / SAM / SOM)

| Layer | Estimate | Key Assumptions | Confidence |
| :--- | :--- | :--- | :--- |
| **TAM** | $2.5B | Thị trường AI EdTech toàn cầu tăng trưởng ~36% mỗi năm. | Medium |
| **SAM** | $15M | ~2 triệu học sinh tại Hà Nội/HCM thuộc nhóm gia đình sẵn sàng chi cho STEM/AI. | Medium |
| **SOM** | $250k | Mục tiêu đạt 5,000 người dùng trả phí (B2C) và 10 hợp tác B2B trong 2 năm đầu. | High |

**Top 3 Unknowns:**
1.  Sự chấp nhận của phụ huynh khi sản phẩm được gắn nhãn là "Game".
2.  Chi phí vận hành mô hình ngôn ngữ lớn (LLM) ở quy mô người dùng cao.
3.  Khả năng cân bằng giữa tính giải trí (Fun) và tính giáo dục (Learning).

---

## 7. Next Steps for Day 17
* Xác định **Core Game Loop**: Hành động lặp đi lặp lại nào của trẻ sẽ dẫn đến việc học AI hiệu quả nhất?
* Thiết kế **Prototype** cho tính năng "Huấn luyện AI Pet" đầu tiên.
* Xác định chỉ số **North Star Metric**: Ví dụ: "Số lượng AI Agent được trẻ xuất bản thành công mỗi tháng".
