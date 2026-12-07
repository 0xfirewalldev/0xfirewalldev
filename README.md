<img src="https://avatars.githubusercontent.com/u/237558725?v=4" width="120" align="right" alt="0xfirewalldev avatar" />

# Kesiena Micah Irikefe · `0xfirewalldev`

**Full-stack engineer and application security practitioner.** I build type-safe web and mobile systems with enforced authorization boundaries, then attack them.

**Open to:** Full-stack and Product Security Engineering roles

[Portfolio](https://irikefekesiena.vercel.app) · [X](https://x.com/DevTech_Coder23) · [Email](mailto:micahkesiena@gmail.com)

---

## Currently building

### [LeakLens](https://github.com/0xfirewalldev/leaklens) — find the secret before it ships

A zero-upload secret scanner: **37 detectors**, a browser playground that never sends your code anywhere, a zero-dependency CLI, and a GitHub Action that fails the build on a leaked key.

[![CI](https://github.com/0xfirewalldev/leaklens/actions/workflows/ci.yml/badge.svg)](https://github.com/0xfirewalldev/leaklens/actions/workflows/ci.yml) [![MIT](https://img.shields.io/badge/license-MIT-c9f75a.svg)](https://github.com/0xfirewalldev/leaklens/blob/main/LICENSE)

```bash
npm install && npm run dev     # playground, scans locally
node dist-cli/leaklens.js . --fail-on=high   # CI gate
```

Most leaks are boring: a staging `.env` in a commit, a webhook URL in a README, a service-role key pasted into a ticket. LeakLens makes that check free, offline and fast, and every detector is ~10 lines — so it is also the easiest way in as a contributor.

## Security engineering

- **Authn/session:** OAuth 2.0 + PKCE, HMAC-SHA256 signed cookies
- **Authz:** RBAC, IDOR-safe server actions (ownership verified server-side on every mutation)
- **Data layer:** PostgreSQL RLS with CI regression gates on policy diffs
- **Uploads:** magic-byte validation, not extension or MIME trust
- **Offensive:** Burp Suite, OWASP ZAP, ffuf, nmap — under authorization only

## Featured projects

| Project | What it demonstrates | Stack |
|---|---|---|
| [**LeakLens**](https://github.com/0xfirewalldev/leaklens) | Secret scanning engine shared by a browser playground, a CLI and a GitHub Action. 37 detectors, entropy scoring, redacted reports, zero upload. | TypeScript, React, Vite, Vitest |
| [**Vertex Canvas**](https://github.com/0xfirewalldev/KanbanTool) · [live](https://vertexcanvas.vercel.app) | Real-time collaborative kanban. Custom OAuth/PKCE, signed sessions, IDOR-hardened actions. Controls documented in [`SECURITY.md`](https://github.com/0xfirewalldev/KanbanTool/blob/main/SECURITY.md). | Next.js, TypeScript, Prisma, Supabase |
| [**Clone**](https://github.com/0xfirewalldev/Clone) | Short-video social app (feeds, stories, DMs, push). CI fails on unreviewed RLS policy changes. | Expo, React Native, Supabase |
| [**E&A Atelier**](https://github.com/0xfirewalldev/E-A_Atelier) · [live](https://eaatelier.vercel.app) | Production storefront for a fashion brand. Checkout flow, asset optimization. | Next.js, Tailwind |
| [**Doctor Appointment Service**](https://github.com/0xfirewalldev/DoctorAppointmentService_Backend) | Role-segregated scheduling API, transactional booking locks, containerized deploy. | Spring Boot, PostgreSQL, Railway |

## Stack

`TypeScript` `Next.js` `React` `React Native` `Expo` `Node.js` `Hono` `FastAPI` `Python` `Spring Boot` `PostgreSQL` `Prisma` `Drizzle` `Supabase` `Tailwind` `Vite` `Vitest` `Docker` `GitHub Actions` `Linux`

---

<sub>Building small, sharp, security-minded tools in public. Fork it, break it, open an issue.</sub>
