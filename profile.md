# Chalid Ade Rahman — Senior Frontend Engineer

React · Next.js · TypeScript · 8+ years · Remote from East Java, Indonesia (GMT+7)

- Email: chalidade@gmail.com
- Portfolio: https://chalidade.github.io/
- GitHub: https://github.com/chalidade
- LinkedIn: https://www.linkedin.com/in/chalidaderahman/
- Devlog: https://chalidade.github.io/log/
- Availability: open to remote roles and projects. Deep-work hours overlap European afternoons and US Pacific mornings.

## Summary

Senior Frontend Engineer with 8+ years building production web apps for global teams across EdTech, logistics and fintech. Architects and ships React / Next.js applications that scale, TypeScript-first, with full-stack range across Laravel and Node.js. AI-assisted (agentic) development with Claude Code is part of the daily workflow; he owns the architecture, constraints and review.

Key numbers:

- 8+ years shipping production web apps
- 2,500+ merged pull requests since 2021 (work account, private repositories)
- 2,675 contributions in the past 12 months, the most of any year
- 5,000+ learners worldwide on a Learning Reinforcement app he led
- −35% page load time after a performance pass

## Experience

### The KPI Institute — Melbourne, Australia (remote) · Sep 2020 – present

**IT Project Manager (Hands-on Technical Lead) · Nov 2025 – present**

- Promoted after five years to run technical delivery while staying the lead frontend engineer.
- Ships production React / Next.js / TypeScript code daily.
- Sole frontend engineer on the Lerero v2 rebuild (white-label LMS + course marketplace) after the team was downsized, taking it to production.
- Owns end-to-end delivery: scope, timeline, stakeholders and the code.

**Software Developer · Sep 2020 – Nov 2025**

- Built and deployed a Learning Reinforcement web app used by 5,000+ learners worldwide.
- Cut page load time by 35% and raised developer efficiency by 70% through reusable component architecture.
- Led frontend development and mentored 3 junior engineers; on-time delivery improved 80% with Agile practices.

Contributions on the work account (GitHub contribution graph, private repositories):

| Year | Contributions | Focus |
| --- | ---: | --- |
| 2021 | 941 | Lerero frontend and the Learning Reinforcement app |
| 2022 | 667 | Lerero LMS frontend |
| 2023 | 1,383 | LMS and the course marketplace |
| 2024 | 938 | LMS and marketplace |
| 2025 | 1,207 | Code review grew to 36% of activity; promoted to technical lead |
| Past 12 months | 2,675 | Sole frontend engineer on Lerero v2, 490+ merged PRs |

### theOrigo Ltd — Hong Kong (remote) · Full Stack Developer (contract) · Apr 2021 – Dec 2021

- Improved functionality and UX for Consumer Council Hong Kong: consumer advice centres, the monthly magazine and a site for mainland visitors.
- Developed features for Oxfam Hong Kong's global initiatives, donations and advocacy campaigns.
- Stack: PHP, Laravel, JavaScript, React.

### PT EDI Indonesia — Jakarta · Full Stack Developer · Sep 2019 – Apr 2021

- Led React-based non-container operating systems for IPC / Pelindo II (Banten and Palembang ports), integrated with the New Billing System.
- Architected a reusable global API: development 80% faster and 60% cheaper.
- Reduced manual processes by 40%; built real-time operational and financial dashboards and bank-payment integrations.
- Stack: React, Lumen / Laravel, PHP, MySQL.

### Freelance Full-Stack Developer — Indonesia · Jan 2018 – Jan 2021

Delivered 10+ web applications across logistics, energy, education and safety for clients including PT Jasa Marga (fleet tracking dashboards), PT Pertamina (fuel terminal reporting), PT Semen Gresik and PT PJB (safety inspection systems). Stack: PHP, Laravel, JavaScript, MySQL.

## Selected work

### Covatom (formerly Saling Jaga) — offline-first communication app (founder, solo build)

https://covatom.com

Chat, calls and SOS that keep working when the signal is gone: after an earthquake, on a trail, or in a crowd that jams the towers. Phones connect directly to the phones around them, with no SIM, internet or server.

- Wi-Fi Direct for calls, walkie-talkie, chat, photos, an offline map, roll call and SOS within a group (50–100 m); Bluetooth hops for SOS and short messages; LoRa radios for kilometres.
- When a network is up, private messages reach far contacts over Nostr, found by username.
- Every link encrypted on its own (ECDH P-256, HKDF, AES-256-GCM); group messages end-to-end encrypted and signed by their sender; the identity key is kept in the phone's secure hardware.
- Custom binary protocol over TCP, no third-party libraries, ~700 KB APK (v0.63, Nov 2026).
- Traction: 4,000+ APK downloads in its first week; 1.7M Threads views, 722K viewers and +2,700 followers in November 2026.
- Android in closed testing on Google Play; iPhones and laptops join a group through the browser.
- Stack: Android (Java), iOS (Swift), Wi-Fi Direct, Bluetooth, LoRa (Meshtastic), Nostr, GitHub Actions. Built with Claude Code; he sets the protocol and security design and tests every build on real phones.

### Lerero v2 — white-label LMS & course marketplace (The KPI Institute)

https://lms-v2.lerero.com · https://marketplace-v2.lerero.com

A ground-up redesign of a multi-tenant learning platform: training providers build courses from ~25 interactive activity types (quizzes, proctored assessments, SCORM, instructor-led sessions, games, learning reinforcement), sell them through a Stripe storefront, and run everything under their own brand and domain. Sole frontend engineer after the team was downsized.

- ~25 activity types, 5 user roles, EN/ID localisation, 1,100+ TypeScript files.
- Stack: Next.js 14/15, React 19, TypeScript, Zustand, Redux Toolkit, Tailwind, Stripe, i18next, Playwright, Sentry, AWS Amplify.

### jobfair.co.id — virtual job fair (solo)

https://jobfair.co.id

A job fair visitors walk through as a character: company stands, live seminars, HR calls, a company portal and an organiser hub. Live since a hybrid job fair opened on 30 October 2026.

- Coin purchases on an append-only ledger with idempotency keys and per-user database locks; each charge is written in the same transaction as what it buys.
- Webhooks from three payment gateways (Xendit, Midtrans, BorderPay) verified before any coin is credited.
- Movement broadcast as intent rather than position: simulated realtime traffic for 100 players cut from ~4,560 to 58 messages/s.
- 187 merged PRs, 195 test files.
- Stack: Next.js 15, React 19, TypeScript, PostgreSQL, Drizzle, Supabase Realtime, Vitest.

### toowl — free browser-only toolbox (solo)

https://toowl.my.id · source: https://github.com/chalidade/tools

150+ tools for PDF, Office, image, video, audio, music and QR files, developer work, everyday calculators and emergencies, with new tools added daily. Everything runs in the browser, so files never leave the device. Indonesian and English; on the App Store (Capacitor), as a free plugin on WordPress.org (https://wordpress.org/plugins/toowl/), and as npm packages under @chalidade (web components with a headless API). A security audit fixed script injection through crafted .docx files, blocked remote images in Office files and stripped hidden GPS from embedded JPEG previews.

- Stack: React, TypeScript, Vite, WebAssembly (pdf.js, qpdf), WebCodecs, WebGPU.

### Other builds

- Kita Berkembang (https://kitaberkembang.com): store builder for Indonesian small businesses on WordPress Multisite; orders go to WhatsApp, prices are recomputed on the server; 104 PHPUnit + 32 Playwright tests in CI.
- Kuliah Indo: learning platform for Indonesian university students, live for two years, 600+ registered students. Laravel, PHP, MySQL.
- weeknoo (https://github.com/chalidade/weeknoo): a website workspace that turns a prompt into a deployed site, an Android APK or a WordPress block theme.

## Skills

- Frontend: React, Next.js (App Router), TypeScript, Redux, Zustand, Tailwind CSS, HTML5/CSS3, performance optimisation
- Backend: Node.js, PHP, Laravel, Lumen, PostgreSQL, WordPress Multisite, REST, GraphQL
- Testing & quality: Jest, Vitest, Playwright, PHPUnit, code review, CI/CD (GitHub Actions)
- AI & agentic development: Claude Code, local LLMs (Ollama), reviewing and securing AI-generated code, prompt engineering, structured outputs
- Tools: Git, Docker, Jira, Postman, Vercel
- Leadership: Agile/Scrum, sprint planning, mentoring, remote teams, cross-functional collaboration

## Education, certifications, languages

- Electronic Engineering Polytechnic Institute of Surabaya (EEPIS / PENS): Associate of Science, Telecommunication Engineering, 2016–2019
- Meta: React Basics, Programming with JavaScript, HTML and CSS in Depth, Version Control, Introduction to Front-End Development
- HKUST: Front-End Web UI Frameworks and Tools: Bootstrap 4 (with Honors)
- English: professional working proficiency (daily working language with Australian and Hong Kong teams since 2019)
- Bahasa Indonesia: native

## Community

- Founder, @sambatngoding (Indonesian programming YouTube community)
- Speaker, "Surviving and Thriving: Insights from Senior Developers" (Webinar 3.0, Feb 2024)
- Mentor, Full Stack Developer Bootcamp (Peduli Digital, 2021)
