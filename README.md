<img src="https://avatars.githubusercontent.com/u/237558725?v=4" width="115" align="right" alt="0xfirewalldev avatar" />

# Kesiena Micah Irikefe · `0xfirewalldev`

**Full-stack and product security engineer.** I build web and mobile systems with server-side authorization checks, then test them to show the controls hold.

[![Portfolio](https://img.shields.io/badge/Portfolio-irikefekesiena.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://irikefekesiena.vercel.app)
[![Engineering Blog](https://img.shields.io/badge/Blog-zero--js--blog.vercel.app-111827?style=flat-square&logo=astro&logoColor=white)](https://zero-js-blog.vercel.app)
[![X](https://img.shields.io/badge/@fullstackmicah-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/fullstackmicah)
[![Email](https://img.shields.io/badge/micahkesiena@gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:micahkesiena@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-111827?style=flat-square&logo=adobeacrobatreader&logoColor=white)](https://irikefekesiena.vercel.app/Kesiena-Irikefe-Resume.pdf)

> **Open to work:** full-stack and product security engineering roles. Remote or relocation.

## At a glance

- **I ship tools.** [secret-check](https://github.com/0xfirewalldev/secret-check) is a public GitHub Action with a tagged release (`v1.0.0`), green CI, and 8 end-to-end tests.
- **I share one engine.** The [LeakLens](https://github.com/0xfirewalldev/leaklens) engine has 37 secret detectors and powers a browser demo, a CLI, and secret-check.
- **I secure what I build.** OAuth 2.0 + PKCE, signed session cookies, role-based access, and PostgreSQL row-level security. I write up the review, the fix, and the test.

## Featured: [secret-check](https://github.com/0xfirewalldev/secret-check) · [Release v1.0.0](https://github.com/0xfirewalldev/secret-check/releases/tag/v1) · [Demo](https://leaklens-psi.vercel.app)

A GitHub Action that catches leaked secrets in pull requests. It scans only the changed files, posts one comment with every value masked, and fails the check when a key looks real.

[![CI](https://github.com/0xfirewalldev/secret-check/actions/workflows/ci.yml/badge.svg)](https://github.com/0xfirewalldev/secret-check/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-c9f75a.svg?style=flat-square)](https://github.com/0xfirewalldev/secret-check/blob/main/LICENSE)

![secret-check comment on a pull request](https://raw.githubusercontent.com/0xfirewalldev/secret-check/main/assets/comment-demo.png)

```yaml
      - uses: actions/checkout@v4
      - uses: 0xfirewalldev/secret-check@v1
        with:
          fail-on: high
```

**Shows:** a small composite Action, the LeakLens engine bundled at a pinned commit (no scanner download at setup), one comment that updates per commit, and limits stated in the README.

## Selected projects

| Project | Highlights | Stack |
| :--- | :--- | :--- |
| [**Cordon**](https://github.com/0xfirewalldev/Cordon) | Fail-closed security engagement platform. Two-person scope approval, DNS rebinding defense, hash-chained audit logs, Linux network isolation. | TypeScript, Node.js, NetNS |
| [**LeakLens**](https://github.com/0xfirewalldev/leaklens) · [Demo](https://leaklens-psi.vercel.app) | Zero-upload secret scanner. 37 detectors in one engine for browser, CLI, and GitHub Action. All output masked. | TypeScript, React, Vitest |
| [**Vertex Canvas**](https://github.com/0xfirewalldev/VertexCanvas) · [Live](https://vertexcanvas.vercel.app) | Real-time Kanban board. OAuth 2.0/PKCE, signed sessions, IDOR-hardened mutations in [`SECURITY.md`](https://github.com/0xfirewalldev/VertexCanvas/blob/main/SECURITY.md). | Next.js, TypeScript, Prisma, PostgreSQL |
| [**Clone**](https://github.com/0xfirewalldev/Clone) | Short-video social mobile app. CI checks for row-level security policy drift and access rules. | Expo, React Native, Supabase |
| [**E&A Atelier**](https://github.com/0xfirewalldev/E-A_Atelier) · [Live](https://eaatelier.vercel.app) | E-commerce storefront for a crochet studio. Multi-currency pricing, bespoke orders, hardened checkout flow. | Next.js, TypeScript, Tailwind CSS |
| [**Doctor Appointment API**](https://github.com/0xfirewalldev/DoctorAppointmentService_Backend) · [Live frontend](https://doctor-appointment-service-frontend.vercel.app) | Role-segregated booking backend with transactional locks and containerized deployment. | Java, Spring Boot, PostgreSQL |

**More on GitHub:** [Next-Ecommerce](https://github.com/0xfirewalldev/Next-Ecommerce) · [Apex-Engine](https://github.com/0xfirewalldev/Apex-Engine) · [VulnTrack-Lite](https://github.com/0xfirewalldev/VulnTrack-Lite) · [WebHook-Triage-Operator](https://github.com/0xfirewalldev/WebHook-Triage-Operator) · [AuthScript](https://github.com/0xfirewalldev/AuthScript) · [Sizer.io](https://github.com/0xfirewalldev/Sizer.io)

## Security engineering

- **Auth:** OAuth 2.0 + PKCE, `HMAC-SHA256` signed HTTP-only cookies, token rotation, anti-CSRF.
- **Access control:** RBAC and IDOR-resistant server actions. Ownership and tenant checks on every server change.
- **Data:** PostgreSQL Row-Level Security with CI checks against unreviewed policy drift.
- **Input and execution:** Magic-byte file checks, strict CSPs, rate limits, fail-closed guards.
- **Testing:** Scoped web and API tests with Burp Suite, OWASP ZAP, `ffuf`, `sqlmap`, and `nmap` *(with written authorization)*.

## Writing

- [Cordon: A Fail-Closed Guardrail for Authorized Security Tooling](https://zero-js-blog.vercel.app/blog/cordon-fail-closed-scope-guard/)
- [LeakLens: A Secret Scanner That Never Uploads Your Secrets](https://zero-js-blog.vercel.app/blog/leaklens-zero-upload-secret-scanner/)
- [Reviewing My Own Kanban Tool: What Was Broken and What I Fixed](https://zero-js-blog.vercel.app/blog/kanbantool-review-and-improvements/)
- [secret-check: Catching Leaked Secrets Before the Pull Request Merges](https://zero-js-blog.vercel.app/blog/secret-check-catch-leaks-in-pull-requests/)

## Stack

`TypeScript` · `JavaScript` · `Python` · `Java` · `SQL` · `Bash`  
`Next.js` · `React` · `Astro` · `React Native` · `Expo` · `Tailwind CSS`  
`Node.js` · `Hono` · `FastAPI` · `Spring Boot` · `PostgreSQL` · `Prisma` · `Drizzle` · `Redis` · `Supabase`  
`Docker` · `Linux` · `GitHub Actions` · `Vitest`

**Start here:** [secret-check README](https://github.com/0xfirewalldev/secret-check#readme) · [LeakLens demo](https://leaklens-psi.vercel.app) · [`SECURITY.md`](https://github.com/0xfirewalldev/VertexCanvas/blob/main/SECURITY.md)
