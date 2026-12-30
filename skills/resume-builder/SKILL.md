---
name: resume-builder
description: Edit, tailor or rebuild the owner's one-page LaTeX resume (SWE, AI, business, finance or quant variants) following standing resume rules, with compile, page-count and spillover checks.
---

# Resume builder

Use for any change to the owner's resume: edits, new bullets, reordering, tailoring to a posting, or role-specific variants.

## Source of truth
1. The newest resume in the conversation or Project (e.g. `03_resume.md` holding the current LaTeX, or an uploaded `.tex`/PDF).
2. Never rebuild the resume from memory of earlier conversation text.

## Standing rules (fill in your own)
- Exactly one page, letter size, LaTeX ({{TEMPLATE}}, e.g. Jake's resume template).
- {{STYLE_RULES}} (e.g. no em dashes anywhere: use a colon, parentheses, a middle dot or a comma instead).
- {{PRIVACY_RULES}} (e.g. no coursework, no school dates).
- Education: {{format}}.
- Experience order: {{default order}}.
- No tech-stack line under project titles. Put tech in Skills and name it inside bullets.
- Contact line: {{format, e.g. phone with country code, email, LinkedIn, GitHub, website}}.
- Bold key numbers and key terms so recruiters can scan.
- Aim for 3 bullets per entry. Each bullet fills its line: no 1-2 word spillover onto a second line, no very short bullets leaving big white space.
- Not cramped, but no large empty gaps.
- No hidden white text.

## Truthfulness rules
- Never invent numbers, results, users, tools or personal contributions. If a stronger bullet needs a number the owner hasn't given, ask for it or leave the bullet without it.
- Team achievements stay credited to the team ("raised $X alongside teammates").
- An ask is not an outcome: "seeking $X" never becomes "secured $X".
- Don't add skills the owner hasn't confirmed, even if a posting asks for them.
- Keep a **verified facts bank** in this skill or in 01: every role, date range, number and award, with where it came from. Bullets draw only from it.

## Tailoring to a role
Tailor to the specific title and job spec; recruiters sift fast. For engineering roles, lead with technical projects and surface technical decisions. For business, finance or quant roles, lead with analytics, research and leadership. Mirror the posting's real keywords only where they're true. Keep every rule above.

## Workflow
1. Copy the current source to a working file. Make the edits.
2. Compile: `pdflatex -interaction=nonstopmode resume.tex`.
3. Check, and fix before delivering:
   - One page: the log says `Output written on resume.pdf (1 page`.
   - Banned characters: e.g. `grep -c "—" resume.tex` and `pdftotext resume.pdf - | grep -c "—"` both return 0, and the source has no `---`.
   - Spillover: `pdftotext -layout resume.pdf -` and look for bullet continuation lines with only 1-2 words; shorten or lengthen those bullets.
   - Look at it: `pdftoppm -png -r 90 resume.pdf page` and view the image for gaps, cramped spots and alignment.
   - Links: the PDF's mailto and profile annotations point to the right targets.
4. To fit one page, prefer in this order: tighten wording of bullets that wrap, small spacing tweaks, then margins (no smaller than about 0.3in top and bottom). Say what was cut if content is removed.
5. Deliver the PDF and the `.tex`, named `{{First}}_{{Last}}_<Variant>_x.x.x` with each variant versioned separately, and summarize what changed in a few lines. If a change needs a fact you don't have, say so instead of guessing.
6. Record the new version and what changed in the update file (state-update skill) so the resume history stays current.
