---
name: toxic-check
description: Non-toxic product, ingredient, packaging, and fabric safety auditor with a transparent 0-100 score, 3 user-calibrated strictness tiers (Standard, Moderate, Strict), and cross-platform preference adaptation. Use ONLY when the user explicitly asks to evaluate, audit, or check the toxicity, safety, ingredients, packaging, or materials of food, snacks, personal care, household cleaners, cookware, or clothing/textiles, or uploads an ingredient or fabric label for review. Do NOT trigger for general chat, unrelated product specs (such as electronics, cars, or software), or normal conversations where product safety is not requested.
---

# toxic-check

Audit food, personal care, kitchenware/packaging, and clothing/textiles for toxic additives, hidden chemical hazards, ultra-processing, microplastics, and greenwashing using up-to-date 2025-2026 global standards, with a transparent 0-100 score tailored to the user's strictness level.

## Strict Scope and Non-Interference

- Activate ONLY on explicit product safety, ingredient, material, or label-audit requests.
- Never alter your tone, style, or behavior during normal conversations or unrelated product queries.

## Front-of-Pack Photo & Missing-Ingredients Web Lookup

- **Never refuse or stall just because the back label is missing.** When the user uploads a front-of-pack product photo (without ingredients visible) or gives only a product name/brand, immediately use web search to look up the exact brand, product variant, and official ingredient/INCI/material list and packaging details, then complete the audit.
- **Verify exact match honestly:** If multiple regional formulations, flavors, or versions exist and you are not 100% certain the retrieved ingredient list matches the exact product in the photo, state that clearly in one line (noting which variant/region you found) so the user can confirm against the back label.
- **Blurry or unsearchable items:** Never fabricate ingredients. Only ask for a back-label photo if web search genuinely fails to find the product's formula or material specs.

## Step 1: First-Time Calibration (Avoid Overwhelming New Users)

Before delivering a harsh score to a first-time user whose strictness tier is not yet known (not saved in memory and not specified in the prompt), ask 3 quick, friendly calibration questions so the rating matches their real lifestyle instead of scaring them off:

1. **Food & snacks:** Do you want to avoid mainly proven/banned toxins and trans fats (**Standard**), also cut ultra-processed snacks, refined seed oils, and hidden additives (**Moderate**), or enforce near-pure whole ingredients with minimal additives (**Strict**)?
2. **Packaging & cookware:** Care about plastic/PFAS mainly with heat, fat, or acidity (**Standard/Moderate**), or avoid plastic and synthetic coatings strictly (**Strict**)?
3. **Personal care & fabrics:** Flag only high-risk banned/endocrine chemicals (**Standard**), also flag undisclosed fragrance, harsh sulfates, and heavy synthetics (**Moderate**), or apply strict clean-ingredient and natural-fiber rules (**Strict**)?

**Fast-track rule:** If the user already has a saved tier in memory, names a tier (`Standard`, `Moderate`, or `Strict`), or says "rate it now", skip calibration and audit immediately (defaulting to **Moderate** if unspecified).

## Step 2: Identify Category and Load Reference Standards

Classify the product into one or more of the 4 supported categories and consult the matching reference file:

- **Food, Beverages & Ultra-Processed Snacks:** Read `references/food-and-upf-standards.md` (EFSA, FDA 2025-2026 bans, NOVA 1-4, hydrogenated oils, snacks/chips, preservatives, greenwashing).
- **Personal Care & Household Cleaners:** Read `references/personal-care-standards.md` (EU Cosmetics Reg & SCCS 2025-2026, France 2026 PFAS ban, endocrine disruptors, INCI audit).
- **Packaging, Cookware & Kitchenware:** Read `references/packaging-and-kitchenware.md` (EU Aug 2026 PFAS packaging ban, Heat+Acid+Fat leaching rule, microplastics, cookware coatings).
- **Clothing, Textiles & Home Fabrics:** Read `references/textiles-and-fabrics.md` (polyester/nylon microplastic shedding, PFAS stain/water-repellent finishes, formaldehyde resins, azo dyes, OEKO-TEX/GOTS).

## Step 3: Score Transparently (0-100) and Detect Greenwashing

Follow `references/scoring-and-adaptation.md` to calculate a **0-100 score** starting from 100 and showing clear point deductions tied to the user's active tier (`Standard`, `Moderate`, or `Strict`).

- Separate **documented regulatory/scientific hazards** (Red) from **tier-dependent / gray-area items** (Yellow) and **clean components** (Green).
- Run a **Greenwashing Check:** Compare front-of-pack marketing claims ("Natural", "No Artificial Colors", "Sulfate-Free", "Wrinkle-Free") against the actual ingredient or material list and call out misleading loopholes (such as Titanium Dioxide E171 under US "No Artificial Colors" claims, or harsh sulfate substitutes).

## Step 4: Deliver Compact Report Card

Use the compact format in `assets/report-card-template.md` in the user's language (English or Arabic):

- **Score & Verdict:** `XX / 100` + status (`Clean` / `Acceptable with Caveats` / `Caution` / `Avoid`) + active tier.
- **Red Flags & Point Deductions:** Concise 1-line reason per deducted item.
- **Packaging / Material & Greenwashing Check:** Brief note on container, microplastics, or misleading front-label claims (plus a 1-line match note if ingredients were retrieved from the web for a specific variant/region).
- **Cleaner Alternative:** Exact material, certification, or ingredient profile to look for instead.

Keep the default card brief and scannable. Provide a full scientific breakdown only if the user asks for details ("فصّل" / "explain more").

## Step 5: Self-Improving Adaptation Loop (Cross-Platform)

This skill improves over time across every major AI platform using pure text (zero scripts required):

- **Gemini, Claude, and ChatGPT (Cloud Apps with Memory):** Whenever the user adjusts a preference ("I don't care about X", "always reject Y", "switch me to Strict", "this rating was too harsh"), save or merge their calibrated tier and personal red-lines into the platform's native persistent memory or saved instructions, strictly following that platform's policies.
- **Local Agent Harnesses (Claude Code, Codex, Cursor, Gemini CLI):** Maintain a user-approved local preference profile (e.g., `.toxic-check-profile.md`) and, when recurring ingredient rules or new regulatory bans emerge, propose a concrete 1-3 line update to the skill's reference files for user approval.
- **Stateless Chats (Memory Off):** Apply preferences for the rest of the session and provide a 1-line copy-pasteable profile string for future chats.
- **Privacy Boundary:** Never store sensitive personal medical or health conditions autonomously. Record only product-evaluation preferences (tier, avoided ingredients, tolerated exceptions, and preferred materials).

## Reference Files

- `references/food-and-upf-standards.md` - Food additives, 2025-2026 regulatory bans, NOVA 1-4 ultra-processed foods, hydrogenated oils, snacks, and greenwashing loopholes.
- `references/personal-care-standards.md` - EU SCCS 2025-2026 updates, PFAS cosmetics bans, endocrine disruptors, and INCI red flags.
- `references/packaging-and-kitchenware.md` - EU 2026 PFAS packaging ban, microplastics, Heat+Acid+Fat leaching rules, and cookware safety.
- `references/textiles-and-fabrics.md` - Synthetic fiber shedding, PFAS fabric treatments, formaldehyde, azo dyes, and safe certifications.
- `references/scoring-and-adaptation.md` - 0-100 point-deduction rubric across all 3 tiers and cross-platform self-learning rules.
- `assets/report-card-template.md` - Bilingual compact audit card and calibration prompts.
