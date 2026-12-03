# Automated CI/CD Security, SEO & Googlebot Workflows (`€0` Stack)

Every `.yml` workflow in this folder is a self-contained, read-only (`permissions: contents: read`) GitHub Action designed to catch invisible SEO, security, and link-rot bugs before deployment.

> **Production Proven:** Battle-tested in live production on **[RedMutsu (`redmutsu.org`)](https://redmutsu.org)** (verified with **Qualys SSL Labs A+** transport security).

---

## Detailed Guide to All 6 Bots

### 1. `ssl-security-audit.yml` — SSL Labs A+ & `window.opener` Guard
* **What it catches:**
  * `target="_blank"` links missing `rel="noopener noreferrer"` (blocks *Reverse Tabnabbing* / `window.opener` attacks).
  * Insecure `http://` links that trigger Mixed Content warnings and downgrade TLS grades.
  * Missing `Strict-Transport-Security` (`HSTS`) headers required for a **Qualys SSL Labs A+** rating.
* **When it runs:** Automatically on every push to `main`.

### 2. `googlebot-audit.yml` — Googlebot & Google Discover SEO Auditor
* **What it catches:**
  * Next.js App Router `'use client'` pages missing a sibling `layout.tsx` (which silently inherit the root canonical `/` and get excluded from Google Search).
  * Broken or placeholder routes inside `sitemap.ts` (such as `/undefined`).
  * Google Discover thumbnail blockers (`.svg` images in `openGraph` instead of `.png`/`.jpg` `>= 1200px`, or missing `'max-image-preview': 'large'`).
* **When it runs:** Automatically on every push to `main`.

### 3. `link-doi-checker.yml` — Dead Link & Academic `doi.org` Verifier
* **What it catches:**
  * Broken external URLs (`404` / `500`) and dead academic `https://doi.org...` citations across `.ts`, `.tsx`, `.md`, and `.mdx` files.
* **When it runs:** On every push to `main` + scheduled weekly health check every Monday.

### 4. `secret-leak-scan.yml` — API Key, Token & Credential Leak Guard
* **What it catches:**
  * Accidental commits containing API keys, webhook tokens, private keys, or database credentials anywhere in git history.
* **When it runs:** Automatically on every push to `main`.

### 5. `typecheck.yml` — Full Repository TypeScript Bug Scanner
* **What it catches:**
  * Type mismatches, missing properties, and broken imports across the entire codebase via `tsc --noEmit` before Vercel/production builds.
* **When it runs:** Automatically on every push to `main`.

### 6. `dependency-audit.yml` — NPM Supply-Chain Vulnerability Guard
* **What it catches:**
  * High and critical security vulnerabilities inside third-party `npm` dependencies (`npm audit --audit-level=high`).
* **When it runs:** On every push to `main` + scheduled weekly audit every Monday.

---

## How to Use Any Bot in Your Own Repository

1. Copy the desired `.yml` file(s) from this `workflows/` folder.
2. Paste them into `.github/workflows/` in your own GitHub repository.
3. Commit and push — GitHub Actions runs them automatically for free (`$0`).
