<img src="https://avatars.githubusercontent.com/u/237558725?v=4" width="115" align="right" alt="0xfirewalldev avatar" />

# Kesiena Micah Irikefe · `0xfirewalldev`

**Full-Stack & Product Security Engineer.**  
I build type-safe web and mobile systems with enforced server-side authorization boundaries—then break them to prove the controls hold.

[![Portfolio](https://img.shields.io/badge/Portfolio-irikefekesiena.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://irikefekesiena.vercel.app)
[![Engineering Blog](https://img.shields.io/badge/Blog-zero--js--blog.vercel.app-111827?style=flat-square&logo=astro&logoColor=white)](https://zero-js-blog.vercel.app)
[![X](https://img.shields.io/badge/@fullstackmicah-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/fullstackmicah)
[![Email](https://img.shields.io/badge/micahkesiena@gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:micahkesiena@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-111827?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://irikefekesiena.vercel.app/Kesiena-Irikefe-Resume.pdf)

> **Status:** Open to Full-Stack and Product Security Engineering roles (remote or relocation).

---

### Currently Building: [LeakLens](https://github.com/0xfirewalldev/leaklens)

*Find the secret before it ships — zero-upload secret scanner with 37 detectors, entropy scoring, a local browser playground, a zero-dependency CLI, and a CI gate.*

[![CI](https://github.com/0xfirewalldev/leaklens/actions/workflows/ci.yml/badge.svg)](https://github.com/0xfirewalldev/leaklens/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-c9f75a.svg?style=flat-square)](https://github.com/0xfirewalldev/leaklens/blob/main/LICENSE)

![LeakLens CLI scanning samples/leaky.env and reporting 4 findings](assets/leaklens-cli-demo.svg)

*Real output from the LeakLens CLI on its sample file: secrets are masked, findings are ranked, and the scan exits 1 as a CI gate.*

```bash
npm install && npm run dev                   # Local browser playground (zero network egress)
node dist-cli/leaklens.js . --fail-on=high   # Drop-in CI gate
```

Most leaks aren't sophisticated: a staging `.env` committed at 2 AM, a webhook URL in a `README`, or a service-role key pasted into an issue. Every detector in LeakLens is ~10 lines of TypeScript—making it fast, auditable, and easy to extend.

---

### Security Engineering & Threat Modeling

- **Authentication & Sessions:** OAuth 2.0 + PKCE flows, `HMAC-SHA256` signed HTTP-only cookies, strict token rotation, and anti-CSRF posture.
- **Authorization Architecture:** Fine-grained RBAC and IDOR-resistant server actions—ownership and tenant boundaries verified server-side on every mutation.
- **Data Layer Isolation:** PostgreSQL Row-Level Security (RLS) paired with automated CI policy-diff gates to block unreviewed schema/policy drift.
- **Execution & Input Hardening:** Magic-byte file validation (zero reliance on extensions or `Content-Type` headers), strict CSPs, rate limiting, and fail-closed execution guards.
- **Offensive Validation:** Scoped web/API assessments and logic-flaw testing using Burp Suite, OWASP ZAP, `ffuf`, `sqlmap`, and `nmap` *(strictly under written authorization)*.

---

### Selected Systems & Products

| Project | Engineering & Security Highlights | Stack |
| :--- | :--- | :--- |
| [**Cordon**](https://github.com/0xfirewalldev/Cordon) | Fail-closed, scope-enforced security engagement platform. Two-person SHA-256 scope approval, DNS rebinding mitigation via IP pinning, hash-chained tamper-evident audit logs, and Linux network namespace + `iptables` isolation. | TypeScript, Node.js, Linux NetNS |
| [**LeakLens**](https://github.com/0xfirewalldev/leaklens) | Shared secret-scanning engine powering a zero-egress web playground, CLI, and GitHub Action. 37 deterministic + entropy detectors with redacted reporting. | TypeScript, React, Vite, Vitest |
| [**Vertex Canvas**](https://github.com/0xfirewalldev/VertexCanvas) · [Live](https://vertexcanvas.vercel.app) | Real-time collaborative Kanban workspace with custom OAuth 2.0/PKCE, HMAC-signed sessions, and IDOR-hardened mutations documented in [`SECURITY.md`](https://github.com/0xfirewalldev/VertexCanvas/blob/main/SECURITY.md). | Next.js, TypeScript, Prisma, PostgreSQL |
| [**Clone**](https://github.com/0xfirewalldev/Clone) | Short-video social mobile app (feeds, stories, DMs, push notifications) with CI-enforced RLS policy snapshot diffing and semantic access assertions. | Expo, React Native, Supabase |
| [**E&A Atelier**](https://github.com/0xfirewalldev/E-A_Atelier) · [Live](https://eaatelier.vercel.app) | Production e-commerce storefront for an artisanal crochet studio: multi-currency pricing, bespoke commissions, optimized media delivery, and hardened checkout state transitions. | Next.js, TypeScript, Tailwind CSS |
| [**MyPortfolio**](https://github.com/0xfirewalldev/MyPortfolio) · [Live](https://irikefekesiena.vercel.app) · [Resume](https://irikefekesiena.vercel.app/Kesiena-Irikefe-Resume.pdf) | Astro portfolio with a terminal-style UI, a LeakLens CLI download, a one-page PDF resume, strict Content Security Policy headers, and reduced-motion support. | Astro, TypeScript, Tailwind CSS |
| [**Doctor Appointment API**](https://github.com/0xfirewalldev/DoctorAppointmentService_Backend) · [Live frontend](https://doctor-appointment-service-frontend.vercel.app) | Role-segregated healthcare scheduling backend with transactional booking locks and containerized deployment. | Java, Spring Boot, PostgreSQL |

---

### Technical Writing

- **[Cordon: A Fail-Closed Guardrail for Authorized Security Tooling](https://zero-js-blog.vercel.app/blog/cordon-fail-closed-scope-guard/)** — Enforcing cryptographic scope approval, DNS rebinding defense, and kernel-level network isolation for automated security tooling.
- **[LeakLens: A Secret Scanner That Never Uploads Your Secrets](https://zero-js-blog.vercel.app/blog/leaklens-zero-upload-secret-scanner/)** — Building a zero-upload scanner that shares one engine across a browser playground, a CLI, and a GitHub Action.
- **[Reviewing My Own Kanban Tool: What Was Broken and What I Fixed](https://zero-js-blog.vercel.app/blog/kanbantool-review-and-improvements/)** — A security and quality review of Vertex Canvas, with the authorization and session fixes that followed.

---

### Core Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` · `JavaScript` · `Python` · `Java` · `SQL` · `Bash` |
| **Frontend & Mobile** | `Next.js` · `React` · `Astro` · `React Native` · `Expo` · `Tailwind CSS` |
| **Backend & Data** | `Node.js` · `Hono` · `FastAPI` · `Spring Boot` · `PostgreSQL` · `Prisma` · `Drizzle` · `Redis` · `Supabase` |
| **Infra & Tooling** | `Docker` · `Linux (Fedora/Kali)` · `GitHub Actions` · `Vitest` · `Vite` |

---

<sub>Building small, sharp, security-minded systems in public. Fork it, break it, open an issue.</sub>
