# AI Coaching Survey – Google Form Setup

This template converts the survey content from `survey.json` into a ready-to-build Google Form.

## Form structure
- **Form title:** AI Coaching & Workplace Well-Being Survey
- **Description:** Collects feedback on how AI-powered coaching influences work experience, wellbeing, and tool acceptance. Suggested response scale: *1 = Hoàn toàn không đồng ý / Strongly disagree* to *5 = Hoàn toàn đồng ý / Strongly agree*.
- **Sections:** Create one section per lettered category.

## Sections and questions

### A. AI-Powered Coaching & PERMA Framework
1. AI-powered coaching giúp tôi cảm thấy tích cực hơn khi làm việc. (AI-powered coaching helps me feel more positive at work.)
2. AI hỗ trợ giúp tôi tập trung và ít bị xao nhãng hơn trong công việc. (AI support helps me stay focused and less distracted at work.)
3. AI giúp tôi cải thiện giao tiếp hoặc phối hợp với đồng nghiệp/manager. (AI helps me improve communication or coordination with colleagues/managers.)
4. AI giúp tôi hiểu rõ hơn mục tiêu và ý nghĩa công việc. (AI helps me better understand my work goals and purpose.)
5. AI giúp tôi đạt được nhiều kết quả hơn trong công việc. (AI helps me achieve more in my work.)

### B. Job Demands – Resources (JD-R Framework)
1. Công việc hiện tại gây áp lực lớn cho tôi. (My current job puts a high level of pressure on me.)
2. Tôi thường xuyên cảm thấy kiệt sức hoặc mệt mỏi kéo dài khi làm việc. (I often feel exhausted or chronically fatigued at work.)
3. AI giúp giảm bớt khối lượng công việc hoặc áp lực thời gian cho tôi. (AI helps reduce my workload or time pressure.)
4. Các công cụ AI cung cấp đủ thông tin và hỗ trợ kịp thời cho tôi. (AI tools provide adequate and timely support for me.)

### C. Work–Life Balance (WLB)
1. Tôi duy trì được sự cân bằng giữa công việc và cuộc sống cá nhân. (I am able to maintain a good work–life balance.)
2. AI giúp tôi quản lý thời gian làm việc và nghỉ ngơi hiệu quả hơn. (AI helps me manage work and rest time more effectively.)
3. Tôi thường xuyên phải làm việc ngoài giờ hoặc mang việc về nhà. (I often have to work overtime or bring work home.)
4. Tôi hài lòng với mức độ cân bằng cuộc sống – công việc hiện tại. (I am satisfied with my current level of work–life balance.)

### D. Cultural Frameworks (Hall – Hofstede – Lewis)
1. Tôi thích AI đưa hướng dẫn ngắn gọn thay vì quá chi tiết. (I prefer AI to give concise instructions rather than overly detailed ones.)
2. AI phù hợp với phong cách giao tiếp tự nhiên của tôi. (AI matches my natural communication style.)
3. Tôi cảm thấy dễ chia sẻ vấn đề với AI hơn là với cấp trên. (I find it easier to share issues with AI than with my supervisor.)
4. Tôi thích AI đưa lời khuyên có tính cá nhân hóa. (I prefer AI to give personalized advice.)

### E. Mental Health & Emotional Support
1. Tôi gặp các dấu hiệu căng thẳng như mất ngủ, lo âu hoặc giảm tập trung. (I experience stress symptoms such as insomnia, anxiety, or reduced concentration.)
2. Tôi cảm thấy thoải mái khi chia sẻ cảm xúc hoặc khó khăn với AI. (I feel comfortable sharing emotions or concerns with AI.)
3. AI giúp tôi nhận diện và quản lý cảm xúc tốt hơn. (AI helps me identify and manage my emotions better.)

### F. AI Acceptance (TAM/UTAUT)
1. Tôi thấy các công cụ AI dễ sử dụng. (I find AI tools easy to use.)
2. Tôi tin rằng AI mang lại lợi ích rõ ràng cho công việc. (I believe AI provides clear benefits to my work.)
3. Công ty của tôi khuyến khích và hỗ trợ việc sử dụng AI. (My company encourages and supports the use of AI.)
4. Tôi lo ngại rằng AI có thể thay thế công việc của tôi. (I am worried that AI may replace my job.)

### G. Hypnotherapy – Supporting Item
1. Tôi sẵn sàng thử áp dụng các phương pháp thư giãn như hypnosis nếu công ty cung cấp. (I am willing to try relaxation methods such as hypnosis if the company provides them.)

## Recommended question settings
- **Question type:** Likert-scale multiple choice (5-point agreement scale) for all questions.
- **Required:** Turn on “Required” for each question to ensure complete responses.
- **Section behavior:** Enable “Continue to next section” defaults; optionally enable “Response validation” if you need numeric scales.

## Optional Google Sheets import
If you prefer to import questions via Google Sheets:
1. Create a spreadsheet with columns: `Section`, `Question`, `Scale options`.
2. Copy the questions above into rows; set `Scale options` to `1,2,3,4,5` (or the exact labels you want in Google Forms).
3. Use Google Forms → **Import from Sheets** and select the sheet. Map each row to a linear scale question.

This template contains all wording from `survey.json` so you can paste directly into Google Forms.
