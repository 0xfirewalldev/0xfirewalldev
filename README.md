<img src="https://avatars.githubusercontent.com/u/237558725?v=4" width="115" align="right" alt="0xfirewalldev avatar" />

# Kesiena Micah Irikefe · `0xfirewalldev`

**Full-stack and product security engineer.** I build web and mobile systems with server-side authorization checks, then test them to show the controls hold.

[![Portfolio](https://img.shields.io/badge/Portfolio-irikefekesiena.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://irikefekesiena.vercel.app)
[![Engineering Blog](https://img.shields.io/badge/Blog-zero--js--blog.vercel.app-111827?style=flat-square&logo=astro&logoColor=white)](https://zero-js-blog.vercel.app)
[![X](https://img.shields.io/badge/@fullstackmicah-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/fullstackmicah)
[![Email](https://img.shields.io/badge/micahkesiena@gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:micahkesiena@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-111827?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://irikefekesiena.vercel.app/Kesiena-Irikefe-Resume.pdf)

> **Open to work:** full-stack and product security engineering roles. Remote or relocation.

---

## At a glance

- **I ship tools people can use.** [secret-check](https://github.com/0xfirewalldev/secret-check) is a public GitHub Action. It has a tagged release (`v1.0.0`), a green CI run, and 8 end-to-end tests.
- **I build shared engines, not one-off scripts.** The [LeakLens](https://github.com/0xfirewalldev/leaklens) engine has 37 secret detectors. One engine powers a browser playground, a zero-dependency CLI, and the secret-check Action.
- **I secure what I build.** OAuth 2.0 with PKCE, HMAC-signed session cookies, role-based access control, and PostgreSQL row-level security. I write up the review, the fix, and the test.

---

## Featured: [secret-check](https://github.com/0xfirewalldev/secret-check) · [Release v1.0.0](https://github.com/0xfirewalldev/secret-check/releases/tag/v1) · [Demo](https://leaklens-psi.vercel.app)

A GitHub Action that catches leaked secrets in pull requests. It scans only the files a pull request changes, posts one comment with every value masked, and fails the check when a key looks real.

[![CI](https://github.com/0xfirewalldev/secret-check/actions/workflows/ci.yml/badge.svg)](https://github.com/0xfirewalldev/secret-check/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-c9f75a.svg?style=flat-square)](https://github.com/0xfirewalldev/secret-check/blob/main/LICENSE)

![secret-check comment on a pull request](https://raw.githubusercontent.com/0xfirewalldev/secret-check/main/assets/comment-demo.png)

*Real comment text from a test pull request: 3 findings, each value masked.*

```yaml
      - uses: actions/checkout@v4
      - uses: 0xfirewalldev/secret-check@v1
        with:
          fail-on: high
```

**What it shows:** a small composite Action, the LeakLens engine bundled at a pinned commit (no download at setup), one comment per pull request that updates on each commit, and honest limits written in the README.

---

## Selected systems and products

| Project | Engineering and security highlights | Stack |
| :--- | :--- | :--- |
| [**Cordon**](https://github.com/0xfirewalldev/Cordon) | Fail-closed, scope-enforced security engagement platform. Two-person SHA-256 scope approval, DNS rebinding mitigation via IP pinning, hash-chained tamper-evident audit logs, and Linux network namespace + `iptables` isolation. | TypeScript, Node.js, Linux NetNS |
| [**LeakLens**](https://github.com/0xfirewalldev/leaklens) · [Demo](https://leaklens-psi.vercel.app) | Zero-upload secret scanner. Shared engine with 37 deterministic and entropy detectors, powering a browser playground, a CLI, and the secret-check GitHub Action. Output is always masked. | TypeScript, React, Vite, Vitest |
| [**Vertex Canvas**](https://github.com/0xfirewalldev/VertexCanvas) · [Live](https://vertexcanvas.vercel.app) | Real-time collaborative Kanban workspace with custom OAuth 2.0/PKCE, HMAC-signed sessions, and IDOR-hardened mutations documented in [`SECURITY.md`](https://github.com/0xfirewalldev/VertexCanvas/blob/main/SECURITY.md). | Next.js, TypeScript, Prisma, PostgreSQL |
| [**Clone**](https://github.com/0xfirewalldev/Clone) | Short-video social mobile app (feeds, stories, DMs, push notifications) with CI-enforced RLS policy snapshot diffing and semantic access assertions. | Expo, React Native, Supabase |
| [**E&A Atelier**](https://github.com/0xfirewalldev/E-A_Atelier) · [Live](https://eaatelier.vercel.app) | E-commerce storefront for an artisanal crochet studio: multi-currency pricing, bespoke commissions, optimized media delivery, and hardened checkout state transitions. | Next.js, TypeScript, Tailwind CSS |
| [**Doctor Appointment API**](https://github.com/0xfirewalldev/DoctorAppointmentService_Backend) · [Live frontend](https://doctor-appointment-service-frontend.vercel.app) | Role-segregated healthcare scheduling backend with transactional booking locks and containerized deployment. | Java, Spring Boot, PostgreSQL |
| [**MyPortfolio**](https://github.com/0xfirewalldev/MyPortfolio) · [Live](https://irikefekesiena.vercel.app) · [Resume](https://irikefekesiena.vercel.app/Kesiena-Irikefe-Resume.pdf) | Astro portfolio with a terminal-style UI, a LeakLens CLI download, a one-page PDF resume, strict Content Security Policy headers, and reduced-motion support. | Astro, TypeScript, Tailwind CSS |

**More on GitHub:** [Next-Ecommerce](https://github.com/0xfirewalldev/Next-Ecommerce) (full store with Stripe checkout and role-based accounts) · [Apex-Engine](https://github.com/0xfirewalldev/Apex-Engine) (backtesting engine with TimescaleDB and a WebSocket feed) · [VulnTrack-Lite](https://github.com/0xfirewalldev/VulnTrack-Lite) (ranks patches by CVSS, EPSS and CISA KEV) · [WebHook-Triage-Operator](https://github.com/0xfirewalldev/WebHook-Triage-Operator) (webhook intake that logs critical events fast) · [AuthScript](https://github.com/0xfirewalldev/AuthScript) (CLI that tests signup and sign-in endpoints) · [Sizer.io](https://github.com/0xfirewalldev/Sizer.io) (position sizing and stop-loss tool for traders)

---

## Security engineering

- **Authentication and sessions:** OAuth 2.0 + PKCE flows, `HMAC-SHA256` signed HTTP-only cookies, strict token rotation, and anti-CSRF posture.
- **Authorization:** Fine-grained RBAC and IDOR-resistant server actions. Ownership and tenant boundaries are checked on the server for every change.
- **Data layer isolation:** PostgreSQL Row-Level Security (RLS) with CI checks that block unreviewed schema or policy drift.
- **Input and execution hardening:** Magic-byte file validation (no reliance on file extensions or `Content-Type` headers), strict CSPs, rate limiting, and fail-closed guards. A bad input never passes a check.
- **Offensive validation:** Scoped web and API assessments and logic-flaw testing with Burp Suite, OWASP ZAP, `ffuf`, `sqlmap`, and `nmap` *(strictly under written authorization)*.

---

## Technical writing

- **[Cordon: A Fail-Closed Guardrail for Authorized Security Tooling](https://zero-js-blog.vercel.app/blog/cordon-fail-closed-scope-guard/)** — Enforcing cryptographic scope approval, DNS rebinding defense, and kernel-level network isolation for automated security tooling.
- **[LeakLens: A Secret Scanner That Never Uploads Your Secrets](https://zero-js-blog.vercel.app/blog/leaklens-zero-upload-secret-scanner/)** — Building a zero-upload scanner that shares one engine across a browser playground, a CLI, and a GitHub Action.
- **[Reviewing My Own Kanban Tool: What Was Broken and What I Fixed](https://zero-js-blog.vercel.app/blog/kanbantool-review-and-improvements/)** — A security and quality review of Vertex Canvas, with the authorization and session fixes that followed.

---

## Core stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `TypeScript` · `JavaScript` · `Python` · `Java` · `SQL` · `Bash` |
| **Frontend and mobile** | `Next.js` · `React` · `Astro` · `React Native` · `Expo` · `Tailwind CSS` |
| **Backend and data** | `Node.js` · `Hono` · `FastAPI` · `Spring Boot` · `PostgreSQL` · `Prisma` · `Drizzle` · `Redis` · `Supabase` |
| **Infra and tooling** | `Docker` · `Linux (Fedora/Kali)` · `GitHub Actions` · `Vitest` · `Vite` |

---

**Best way to evaluate my work:** read the [secret-check README](https://github.com/0xfirewalldev/secret-check#readme), try the [LeakLens demo](https://leaklens-psi.vercel.app), and skim [`SECURITY.md`](https://github.com/0xfirewalldev/VertexCanvas/blob/main/SECURITY.md) in Vertex Canvas. Each one shows what I built, what I tested, and where the limits are.

<sub>Building small, sharp, security-minded systems in public. Fork it, break it, open an issue.</sub>
