# toxic-check

**A 100% pure-text, cross-platform non-toxic product, ingredient, packaging, and fabric safety auditor (`Agent Skill`) with a transparent 0-100 score, 3 calibrated strictness tiers, automatic web lookup for front-of-pack photos, and self-improving user adaptation.**

Works seamlessly in **Gemini (Chat & Task modes)**, **Claude**, **ChatGPT**, **Codex**, and any `SKILL.md`-compatible AI assistant — zero executable scripts, zero interference with normal conversations.

[اقرأ الدليل باللغة العربية (Arabic README)](README.ar.md)

## Key Features

- **4 Real-World Product Categories (Updated for 2025-2026 Standards):**
  1. **Food, Beverages & Ultra-Processed Snacks:** EFSA, EU Reg 1333/2008, US FDA 2025-2026 updates (Red 3 revocation, Feb 2026 E171 "No Artificial Colors" loophole), NOVA 1-4 UPF classification, hydrogenated oils / trans fats, chips & snacks (acrylamide, TBHQ/BHA/BHT, nitrites, flavor enhancers, hidden sugars).
  2. **Personal Care & Household Cleaners:** EU Cosmetics Regulation, SCCS 2025-2026 opinions, France Jan 2026 PFAS cosmetics ban, Triclosan/4-MBC withdrawal, CMR 1A/1B, endocrine disruptors, undisclosed `Parfum`, harsh sulfates, and microplastics.
  3. **Packaging, Cookware & Kitchenware:** EU Aug 2026 PFAS food-packaging ban, EFSA PFAS limits, IARC Group 1 PFOA, Heat + Acid + Fat leaching rule, BPA/BPS/phthalates, and inert alternatives.
  4. **Clothing, Textiles & Home Fabrics:** Polyester/nylon microfiber shedding, PFAS stain/water-repellent finishes (France 2026 ban), formaldehyde wrinkle-free resins, azo dyes, plastisol phthalate prints, and OEKO-TEX Standard 100 / GOTS benchmarks.
- **Automatic Web Lookup for Front-of-Pack Photos:** Upload just the front of a product (no back label needed) and the assistant searches the web for the exact ingredient/material list instead of refusing — while transparently flagging if regional formulations may vary.
- **Friendly 3-Question First-Time Calibration:** Never overwhelms new users with a brutal score on day one. Calibrates to **Standard**, **Moderate**, or **Strict** (with an instant "rate it now" fast-track).
- **Transparent 0-100 Scoring & Greenwashing Check:** Every deduction is explained line by line (`-XX pts` + reason), comparing front-of-pack claims against the actual ingredient/material list.
- **Cross-Platform Self-Improving Adaptation:** Learns your personal red lines and tolerances over time across Gemini, Claude, ChatGPT (via native Memory), and local agents (Claude Code, Codex, Cursor, Gemini CLI) without storing sensitive medical data.
- **Strict Non-Interference:** Never changes your assistant's style in general chat or triggers on unrelated topics.

## Repository Structure

```text
toxic-check/
├── README.md
├── README.ar.md
├── CONTRIBUTING.md
├── LICENSE
└── skills/
    └── toxic-check/                             # 100% Pure-Markdown Skill (Gemini Chat + Task safe)
        ├── SKILL.md                             # Core workflow, strict triggers, web lookup & calibration
        ├── references/
        │   ├── food-and-upf-standards.md        # Category 1: Food, snacks, NOVA 1-4 & 2025-2026 bans
        │   ├── personal-care-standards.md       # Category 2: Cosmetics, cleaners & SCCS 2025-2026
        │   ├── packaging-and-kitchenware.md     # Category 3: Packaging, cookware & microplastics
        │   ├── textiles-and-fabrics.md          # Category 4: Clothing, fabrics & certifications
        │   └── scoring-and-adaptation.md        # 0-100 rubric, 3 tiers & cross-platform learning
        └── assets/
            └── report-card-template.md          # Compact bilingual EN/AR report cards
```

## Quick Installation

### Option 1: Gemini App (Chat & Task Modes)

1. Download or clone this repository.
2. Open **Gemini Skills** and upload the `skills/toxic-check/` folder (100% pure Markdown, zero scripts), or ask Gemini directly to import this repository as a skill.

### Option 2: Agent Skills CLI (Gemini CLI, Claude Code, Codex, Cursor)

```bash
npx skills add fadalexander09-lang/toxic-check --skill toxic-check
```

## Example Usage

Upload a photo of any product front, ingredient label, shampoo bottle, food package, or clothing tag (in English, Arabic, Turkish, or any language) and ask:

> "Check this product with toxic-check"
> "قيّم هذا المنتج"

## Disclaimer

`toxic-check` is an educational product-literacy and ingredient-screening skill based on public regulatory and scientific frameworks (EFSA, EU SCCS, FDA, IARC, NOVA, OEKO-TEX/GOTS). It is not medical advice.

## License

MIT License. See [LICENSE](LICENSE).
