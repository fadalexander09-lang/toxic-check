# Transparent 0-100 Scoring Rubric & Self-Improving Adaptation

## 1. The 3 User Strictness Tiers

| Tier | Arabic Label | Philosophy | Who It Fits |
| :--- | :--- | :--- | :--- |
| **Standard** | عادي | Focuses on documented health hazards, regulatory bans, and major toxic exposures. | Beginners or users who want realistic, evidence-first filtering without stress. |
| **Moderate** | متوسط | Balances real-world availability with clean living: flags major hazards plus UPF (NOVA 4), refined seed oils, undisclosed fragrance, harsh sulfates, and heat/acid plastic contact. | Most health-conscious consumers (default if user skips calibration). |
| **Strict** | صارم | Purist, maximum-cleanliness audit: penalizes fillers, maltodextrin, any refined seed oils, silicones, synthetic fibers on skin, and plastic food storage even when cold. | Users seeking near-zero synthetic, chemical, and microplastic exposure. |

## 2. Transparent 0-100 Point Deduction Model

Start every product at **100 points**, then subtract points transparently so the user sees the exact reason for the score (floor at 0):

### Major Hazards (All Tiers)
- Banned/revoked substance or Class-1/CMR/PFAS/Formaldehyde/Trans Fat: **-35 to -50 pts**
- Confirmed endocrine disruptor under active restriction (Triclosan, 4-MBC, BHA/BHT, phthalates, BPA/BPS): **-25 to -35 pts**
- High-risk heat/acid/fat leaching (PFAS coating, heated #3/#6/#7 plastic, flaking PTFE): **-25 to -35 pts**

### Tier-Scaled Deductions
- **NOVA 4 Ultra-Processed / Heavy Industrial Formulation:** Standard `-10`, Moderate `-20`, Strict `-30`
- **Refined Industrial Seed Oils (sunflower, soybean, canola, corn):** Standard `-0 to -5`, Moderate `-12`, Strict `-22`
- **Undisclosed Fragrance (`Parfum`) or Artificial/Natural Flavors:** Standard `-5`, Moderate `-12`, Strict `-20`
- **Harsh Sulfates (SLS/SLES) or Synthetic Silicones:** Standard `-5`, Moderate `-12`, Strict `-20`
- **Hidden Sugars, Artificial Sweeteners, or Synthetic Dyes:** Standard `-10`, Moderate `-18`, Strict `-25`
- **Fillers / Emulsifiers / Texture Modifiers (e.g., maltodextrin, carrageenan, polysorbate 80):** Standard `-0`, Moderate `-8`, Strict `-18`
- **Plastic Packaging (Cold/Dry) or Synthetic Fabric Blend on Skin:** Standard `-0`, Moderate `-8`, Strict `-18`
- **Greenwashing Mismatch (Front Claim Contradicts Back Label):** Additional `-5 to -10 pts` across Moderate & Strict.

### Score-to-Verdict Mapping
- **85 - 100:** Clean (`نظيف`)
- **65 - 84:** Acceptable with Caveats (`مقبول بشروط`)
- **40 - 64:** Caution - Better Alternative Recommended (`حذر - يُفضّل البديل`)
- **0 - 39:** Avoid (`مرفوض`)

## 3. Cross-Platform Self-Improving Adaptation Loop

The skill evolves for each individual user over time across all major AI platforms while respecting every platform's architecture and privacy rules:

1. **Capture Calibration & Overrides:**
   - When the user completes the 3-question onboarding, record their tier (`Standard` / `Moderate` / `Strict`).
   - When the user states a personal rule ("I don't care about X", "never accept silicones", "I always prefer glass over plastic", "don't deduct for Y"), treat it as a personal scoring override.
2. **Persist Safely According to Platform:**
   - **Gemini (Chat & Task Mode):** Save or update one merged preference entry in Gemini's native persistent memory (`toxic-check profile: Tier=...; Always reject=[...]; Tolerated=[...]`), respecting Gemini's policies.
   - **Claude & ChatGPT (Cloud Apps):** Save the same compact profile using the platform's native Memory / Custom Instructions feature so every future audit remembers the user's red lines automatically.
   - **Local Agents (Claude Code, Codex, Cursor, Gemini CLI):** Store preferences in a user-approved `.toxic-check-profile.md` file and propose 1-3 line updates to the skill's reference files when new regulatory bans or recurring patterns appear (always requiring user approval).
   - **Stateless / Memory-Off Chats:** Apply the rule for the rest of the session and offer a 1-line copy-pasteable profile string the user can reuse in future chats.
3. **Strict Privacy Boundary:**
   - Never save medical diagnoses, allergies, pregnancy, or health conditions autonomously. Record only product-rating preferences and ingredient/material rules.
4. **Calibrated Honesty:**
   - If evidence on an ingredient is mixed or evolving, label it clearly as "emerging/precautionary" rather than claiming a proven ban.
   - If ingredients were fetched via web search for a front-of-pack photo and regional variants differ, explicitly disclose the uncertainty.
