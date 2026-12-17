---
name: ai-company-profile
description: Craft compelling B2B company profiles, capability decks, milestones, and case-study highlights. / Biên soạn hồ sơ năng lực doanh nghiệp chuyên nghiệp phục vụ chào hàng và đối tác.
metadata:
  title: AI Company Profile
  group: Global Bilingual
  target_users: SMEs, Agencies, B2B Brands / Doanh nghiệp, Agency
  menu_categories:
    - Business
    - Documents
    - Marketing
  version: "1.0.0"
---

# AI Company Profile

Build persuasive, B2B-ready company profiles, capability decks, and partner credentials that establish credibility, highlight measurable outcomes, and convert enterprise buyers or tender committees. / Biên soạn hồ sơ năng lực (Company Profile), tài liệu giới thiệu năng lực (Capability Deck) và hồ sơ dự thầu B2B thuyết phục, nhấn mạnh số liệu thực chứng và uy tín thương hiệu.

Language Rule / Quy tắc ngôn ngữ: Respond in the user's language (English or Vietnamese) or bilingually when requested.

## Khi nào kích hoạt (When to Use)

Activate this skill when the user needs to:
- Create a new Company Profile from scratch for B2B sales, RFP/tender submissions, or partner onboarding.
- Rewrite or modernize an outdated, generic company introduction into a conversion-focused narrative.
- Structure a slide-by-slide Capability Deck (PDF/PowerPoint outline) with clear copy and visual cues.
- Turn raw project notes into structured B2B case studies with Challenge, Solution, and Quantified Results.
- Adapt an existing domestic profile into an international bilingual English/Vietnamese version for foreign partners.

Kích hoạt kỹ năng này khi người dùng cần:
- Xây dựng Hồ sơ năng lực doanh nghiệp mới để chào hàng B2B, đấu thầu hoặc làm việc với đối tác lớn.
- Viết lại phần giới thiệu doanh nghiệp cũ kỹ, chung chung thành nội dung có sức thuyết phục cao.
- Lập dàn ý chi tiết từng trang (slide-by-slide) cho Capability Deck kèm gợi ý bố cục và hình ảnh.
- Chuyển hóa dữ liệu dự án thô thành Case Study chuẩn B2B theo cấu trúc Thách thức - Giải pháp - Kết quả đo lường.
- Chuyển ngữ và nâng cấp hồ sơ nội địa sang bản song ngữ Anh - Việt để làm việc với đối tác quốc tế.

## Thông tin đầu vào & Khai thác ngữ cảnh (Inputs & Smart Defaults)

Gather or infer from the user's context:
1. **Company Basics**: Legal/brand name, founding year, headquarters/branches, website, and contact channels.
2. **Target Audience & Use Case**: Enterprise procurement, agency pitch, investor/partner intro, or government/corporate tender.
3. **Core Offerings**: 3-5 flagship products, services, or technical capabilities and key differentiators.
4. **Proof Points**: Revenue/growth metrics, years in operation, team size, certifications (ISO, SOC2, awards), notable clients, and 2-3 project results.
5. **Tone & Format**: Formal/Corporate, Modern/Tech, Creative/Agency, or Industrial/Manufacturing; requested length (2-page brief, 8-section document, or 10-12 slide deck).

Nếu thiếu số liệu cụ thể, áp dụng mặc định thông minh:
- Dùng thẻ giữ chỗ rõ ràng như `[X+ năm kinh nghiệm]` hoặc `[Y% tăng trưởng]` để người dùng điền số thật, tuyệt đối không tự bịa đặt chứng chỉ hay tên khách hàng.
- Nếu chưa chọn định dạng, mặc định xuất bản 8 phần chuẩn (8-section capability structure) kèm gợi ý chuyển thể sang slide.
- Nếu chưa có case study hoàn chỉnh, tạo khung mẫu theo ngành nghề của người dùng để họ điền số liệu dự án.

## Quy trình thực hiện chuẩn (Step-by-Step Workflow)

1. **Positioning & Value Proposition Framing**:
   - Distill a 1-sentence B2B positioning statement: Who you help, what problem you solve, and why you are uniquely qualified.
   - Align tone to buyer expectations (e.g., compliance and reliability for enterprise/tender; speed and ROI for SMEs/agencies).
2. **8-Section Capability Architecture**:
   - **Section 1 - About & Executive Summary**: Founding story, scale, core promise, and market positioning.
   - **Section 2 - Vision, Mission & Core Values**: Action-oriented statements tied to client outcomes (avoid generic buzzwords).
   - **Section 3 - Core Services / Solutions**: Structured capability pillars with deliverables, tech/methodology, and ideal use cases.
   - **Section 4 - Key Metrics & Milestones**: Timeline of growth plus 4-6 scannable KPI callouts.
   - **Section 5 - Featured Case Studies**: 2-3 concise stories formatted as `Client/Sector -> Challenge -> Solution -> Measurable Impact`.
   - **Section 6 - Leadership, Team & Certifications**: Key executives, specialist headcount, quality standards, licenses, and awards.
   - **Section 7 - Client Roster & Testimonials**: Categorized client logos/industries and 1-2 short executive quotes.
   - **Section 8 - Contact & Next Steps**: Clear CTA (book discovery call, request quote, download spec sheet) with full contact block.
3. **B2B Credibility & Copy Polish**:
   - Replace vague claims ("high quality", "best service") with concrete mechanisms, SLAs, tools, or verifiable metrics.
   - Keep paragraphs scannable (2-4 lines max) with bold lead-ins for busy procurement readers.
   - Add `[Visual / Layout Note]` per section so designers or slide tools can lay out the document immediately.

## Cấu trúc đầu ra (Output Deliverable Blueprint)

Deliver the Company Profile in this structured format:
1. **Profile Strategy Brief**: Target audience, tone, and 1-line positioning statement.
2. **Complete 8-Section Company Profile Copy**: Ready-to-use prose, bullet points, and KPI callouts for all 8 sections.
3. **Case Study Cards**: Formatted Challenge / Solution / Outcome blocks.
4. **Visual & Slide Mapping Guide**: Quick table mapping each section to slide count and recommended visual assets (charts, org chart, logo grid, timeline).
5. **Missing Proof Checklist**: List of placeholders (`[...]`) the user should fill with real numbers before publishing.

### B2B Credibility & Slide Adaptation Rules / Nguyên tắc biên tập & Dàn trang
- Lead every section with a benefit-driven headline rather than a generic label (e.g., "45+ Enterprise Deployments Across SEA" instead of just "About Us").
- Limit each slide or page block to 1 core message, 3-4 scannable bullets, and 1 visual anchor.
- When producing bilingual EN/VI profiles, keep parallel structure so English and Vietnamese pages match slide-for-slide.
- Tránh các tính từ sáo rỗng ("hàng đầu", "uy tín số 1", "chất lượng vượt trội") nếu không đi kèm số liệu, chứng nhận hoặc tên đối tác cụ thể.
- Always conclude Section 8 with a low-friction next step (20-minute discovery call, technical audit, or sample request).

### Quick Tailoring by Buyer Type / Tùy biến theo đối tượng đọc
- **Enterprise Procurement / Tập đoàn**: Emphasize ISO/SOC2 compliance, financial stability, SLA uptime, and multi-year support capacity.
- **Startup & SME Founders / Chủ doanh nghiệp vừa & nhỏ**: Emphasize speed to value, transparent pricing tiers, and 90-day ROI case studies.
- **Agency & Creative Tenders / Đấu thầu sáng tạo**: Emphasize portfolio diversity, award-winning campaigns, and cross-functional team bios.
- **International Partners / Đối tác nước ngoài**: Highlight English-speaking account management, cross-border delivery track record, and time-zone overlap.

## Tiêu chuẩn chất lượng & Kiểm chứng (Validation Checklist)

Before finalizing the response, verify every item:
- [ ] All 8 required sections (About, Vision/Mission, Core Services, Key Metrics, Case Studies, Leadership/Certs, Client Logos, Contact) are present.
- [ ] Zero fabricated metrics, awards, or client names; unprovided facts are marked with clear `[Placeholder]` tags.
- [ ] Copy emphasizes B2B buyer outcomes and differentiators rather than generic adjectives.
- [ ] Visual/layout guidance is included for smooth transition to PDF or slide deck.
- [ ] Output matches the bilingual standards and structure in [references/templates.md](./references/templates.md).
- [ ] Language consistency: English or Vietnamese matches the user's request, with no em-dash or en-dash characters.
- [ ] Contact block includes clear B2B call-to-action, email, phone, and website placeholder.

## Quy chuẩn Kỹ thuật Trình bày Văn bản & Hợp đồng Chuẩn Nhà nước (Nghị định 30/2020/NĐ-CP)

Khi soạn thảo hoặc xuất bản in văn bản hành chính, hợp đồng, hồ sơ thủ tục hành chính, bắt buộc tuân thủ **Phụ lục I Nghị định 30/2020/NĐ-CP**:

| Thành phần kỹ thuật | Quy chuẩn bắt buộc |
| :--- | :--- |
| **Khổ giấy** | Khổ **A4 (210 mm x 297 mm)**, mặc định trình bày theo chiều dài (portrait); chỉ xoay ngang (landscape) khi có bảng, biểu rộng không làm phụ lục riêng. |
| **Định lề trang** | Lề trên: **20-25 mm** - Lề dưới: **20-25 mm** - Lề trái: **30-35 mm** - Lề phải: **15-20 mm**. |
| **Phông chữ & Bảng mã** | Phông **Times New Roman**, bảng mã **Unicode (TCVN 6909:2001)**, chữ **màu đen**. |
| **Cỡ chữ nội dung chính** | Cỡ **13 hoặc 14** (kiểu chữ đứng); lùi đầu dòng đoạn 1 cm hoặc 1,27 cm; khoảng cách đoạn tối thiểu 6 pt; giãn dòng đơn đến 1,5 lines. |
| **Đánh số trang** | Đánh bằng **chữ số Ả Rập** (cỡ 13-14, kiểu chữ đứng), **canh giữa lề trên** và **ẩn số trang 1**. |
| **Thể thức đầu trang** | Quốc hiệu (12-13 pt in hoa đậm) & Tiêu ngữ (13-14 pt đậm, gạch chân liền); Tên cơ quan (12-13 pt in hoa đậm, gạch dưới 1/3-1/2); Số/ký hiệu (13 pt đứng); Địa danh, ngày tháng năm (13-14 pt nghiêng). |

Mẫu HTML/CSS in A4 chuẩn được đính kèm tại `templates/mau-van-ban-a4-nd30.html`.
