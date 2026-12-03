# StarNet Bot Library & Open-Source AI Skills (`€0` Stack)

A lightweight, zero-cost collection of automated **GitHub Actions CI/CD security & SEO bots**, **Googlebot / Google Discover auditors**, and **modular AI agent skills (`SKILL.md`)** designed for modern Next.js & TypeScript web applications.

> **Battle-Tested in Production:** Architected and verified live on **[RedMutsu (`redmutsu.org`)](https://redmutsu.org)** — an ephemeral-privacy WebRTC lounge and research-backed digital culture magazine verified with **Qualys SSL Labs A+** transport security.

---

## Included Automated Bots (`workflows/`)

| Workflow File | What It Audits on Every Push |
| :--- | :--- |
| **`googlebot-audit.yml`** | Catches Next.js `'use client'` pages missing a sibling `layout.tsx` (canonical inheritance traps), `/undefined` sitemap routes, and Google Discover image requirements (`>= 1200px`, `max-image-preview: large`). |
| **`ssl-security-audit.yml`** | Audits `target="_blank"` links for `rel="noopener noreferrer"` (`window.opener` protection), enforces HTTPS-only endpoints, and checks strict `HSTS` / security headers. |
| **`link-doi-checker.yml`** | Verifies that all external citations, academic `doi.org` links, and internal routes resolve cleanly without dead links (`404`). |
| **`typecheck.yml`** | Runs full repository TypeScript static analysis before deployment. |
| **`secret-leak-scan.yml`** | Scans commits to prevent accidental exposure of API keys, tokens, or credentials. |
| **`dependency-audit.yml`** | Audits `npm` dependencies against known security vulnerabilities. |

---

## Quick Start (Add Any Bot to Your Repo in 30 Seconds)

1. Copy any `.yml` file from the `workflows/` folder of this repository.
2. Place it inside `.github/workflows/` in your own repository.
3. Push a commit — GitHub Actions will automatically run the audit on every build at **$0 cost**.

---

## Credits & Live Demo

* **Creator:** [Manolis Nitis](https://github.com)
* **Live Production Reference:** [redmutsu.org](https://redmutsu.org)
* **License:** Apache License 2.0
