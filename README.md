# VBS Exposure Risk Barometer (Offline Self-Assessment Prototype)

A single-file, **100% offline** browser tool enabling Swiss federal / VBS (DDPS) employees to anonymously assess both their **Personal Data (PII) Exposure** and **Function / Division Risk** against publicly reported Swiss government and vendor cybersecurity incidents.

## Privacy & Security Guarantees
- **Zero PII collected:** Users select only coarse-grained organizational and hygiene categories (never names, emails, AHV numbers, or unit IDs).
- **Zero network calls:** Enforced via a strict Content Security Policy (`default-src 'none'`). No CDNs, external fonts, APIs, analytics, or localStorage persistence.
- **No leaked data accessed:** Scoring is derived solely from publicly disclosed incident scope and official advisories.

## How to Use
1. Open [index.html](file:///home/user/.gemini/antigravity/scratch/vbs-risk-barometer/index.html) directly in any modern web browser (no web server required).
2. Optionally toggle between **EN**, **DE**, **FR**, and **IT** in the top-right bar.
3. Select your employment status, VBS division, active periods, platform touchpoints, and hygiene profile.
4. Review the live **Risk Barometer**, **4×4 Exposure Matrix**, **Matched Public Incidents**, and **Tailored Defensive Checklist**.
5. Use **Print / Save PDF** to save a local copy of your assessment if needed.

## Updating the Incident Catalog
All incident metadata and matching logic live inside the `INCIDENTS` array in the `<script>` block of `index.html`. To add a newly disclosed breach, append a new object with `id`, `year`, `actor`, `name`, `dataTypes`, `summary`, and an `evaluate(ctx)` function.
