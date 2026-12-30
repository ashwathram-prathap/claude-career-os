---
name: personal-website
description: Build, edit and launch the owner's personal website (plain HTML/CSS on GitHub Pages with a custom domain), walking a beginner through GitHub, domain purchase and DNS step by step.
---

# Personal website

Use when the owner wants to build, change, launch or troubleshoot their personal website, buy or connect a domain, or set up GitHub for it.

## Starting point
- If the Project has a website file (e.g. `07_personal_website.md`), read it first: it holds the current site code, design system, decisions (username, domain, registrar) and launch status. Its code is the source of truth; never rebuild the site from memory.
- If the site repo is attached with push access: make changes on a branch, show a preview, merge only after the owner's yes, then confirm it's live.
- Treat the owner as a beginner unless told otherwise. One step at a time, say exactly where to click, wait for "done" or a screenshot before the next step, explain jargon in a sentence.

## The setup (recommended unless the owner chooses otherwise)
- Plain HTML + CSS, no build tools. Files: `index.html`, `styles.css`, `favicon.svg`, `resume.pdf` (plus extra pages later).
- Hosting: GitHub Pages from a public repo named exactly `USERNAME.github.io`, deployed from branch `main`, folder root. Free address: `https://USERNAME.github.io`.
- Uploading without git: repo > Add file > Upload files > Commit changes.
- Domain: bought by the owner from a registrar. Compare first-year and renewal prices, and re-check prices and student offers (e.g. the GitHub Student Developer Pack) on the official pages before recommending.

## Connecting a custom domain to GitHub Pages
1. Add the domain in the repo's Settings > Pages > Custom domain FIRST, then create DNS records (prevents takeover). Recommend verifying the domain in account Settings > Pages.
2. DNS at the registrar (remove parking/default records first):
   - A, name @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - AAAA, name @: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - CNAME, name www: `USERNAME.github.io` (no repo name)
   - On a proxying DNS provider, start with records unproxied so GitHub can issue the HTTPS certificate.
   - Never use wildcard (*) records.
3. Wait (up to 24 hours), then tick Enforce HTTPS. Test apex and www on phone and laptop.
4. If something fails, check: typos in records, leftover parking records, the CNAME file in the repo matches the domain, propagation time. Verify these IPs against GitHub's current docs if anything looks off.

## Editing the site
- Give COMPLETE replacement files with exact filenames, never partial snippets, then say which files to upload.
- Preview before handing over when possible (desktop and mobile widths).
- Quality floor: responsive to phone width, visible keyboard focus, alt text, good contrast, respects reduced motion, fast (no heavy frameworks), correct title and meta description.
- Keep the established design system unless the owner asks for a redesign: {{DESIGN_SYSTEM}} (colors, fonts, layout rules).

## Content rules
- Only true facts from the owner's current resume and Project files. Never invent numbers, users, links, awards or contributions.
- Respect the owner's privacy rules from the Project instructions (e.g. no phone number on the public resume copy).
- Team results stay credited to the team.
- Keep `resume.pdf` in sync with the current resume; remind the owner to re-upload whenever it changes.
- Replace placeholders only with real values the owner gives.

## Safety
- Never ask for or accept passwords, 2FA codes or card details. The owner makes purchases and signs in.
- Purchases and anything public-facing need the owner's explicit go-ahead.

## After each session
Record decisions and status (username, repo URL, domain, registrar, renewal date, DNS done, HTTPS on, live URL) in the update file so the next thread can continue.
