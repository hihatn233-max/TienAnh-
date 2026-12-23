# TienAnh2011 HUB 2.0 — Groq edition

AI workspace + browser toolbox, built with Node.js and a same-origin AI API proxy.

## Included

- AI Assistant: multi-turn Q&A for study, writing, ideas, planning and coding.
- Server-side integration with Groq's OpenAI-compatible Responses API.
- Server-side API-key storage via `GROQ_API_KEY` (never placed in browser JavaScript).
- Default model: `openai/gpt-oss-20b`; check the current model list and account limits before use.
- Basic abuse protection: 20 requests / IP / 10 minutes, 100 AI requests / server / UTC day by default, input size limits, security headers and no-store API responses.
- Existing browser tools retained: JSON Studio, Base64, URL Encoder, Color Studio, Text Counter, Case Converter, Line Cleaner, Text Compare, Task Board, Quick Notes, Focus Timer and Calculator.
- Responsive layout for desktop and mobile.
- Task, note and favorite data stays in the current browser. AI chat history stays in page memory only.

## Configure locally

Requirements: Node.js 20 or later.

Set these environment variables (never put a real key in source code):

```bash
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
npm start
```

Open http://localhost:3000. Without `GROQ_API_KEY`, the toolbox loads but AI chat cannot answer.

## Deploy to Render

1. Upload this complete project to your Git repository, replacing the previous project files.
2. In Render, open the Node Web Service connected to that repository.
3. Under **Environment**, add `GROQ_API_KEY` and paste your own Groq API key into its Value field. Never put the key in GitHub, HTML, JavaScript, or `render.yaml`.
4. Keep `GROQ_MODEL` as `openai/gpt-oss-20b` unless your provider dashboard lists another model you want to use.
5. Save changes and wait for deployment. Check `/api/health`, then send a short test question in AI Assistant.

Groq offers an account-based free usage tier with limits; it is not unlimited and limits/models can change. Check the official rate-limit and model pages before relying on it. API account setup should be managed by a parent or guardian.

## Privacy and safety

Requests go from this server to Groq. The browser never receives the API key. Do not enter passwords, verification codes, API keys, addresses or other sensitive personal data. The assistant is designed for useful, age-appropriate help and does not bypass safety controls or legal restrictions.

## Verify

```bash
npm run check
```

## Giao diện Sapphire Winter / Christmas Edition
- Chủ đạo xanh sapphire, xanh băng và ánh bạc; điểm nhấn vàng ấm.
- Thêm banner Giáng Sinh với cây thông, hộp quà và chi tiết mùa đông.
- Giữ bố cục responsive, các công cụ hiện có và cấu hình backend Groq hiện tại.
- Đây là bản cập nhật giao diện; việc AI hoạt động vẫn phụ thuộc vào cấu hình Groq hợp lệ và hạn mức API.
