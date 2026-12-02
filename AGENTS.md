# AGENTS.md — VBS / DDPS Exposure Risk Barometer

This file defines project conventions, invariants, and verification workflows for AI coding agents working in this repository.

## Project Overview
A single-file, **100% offline**, zero-dependency static web application (`index.html`) that lets Swiss federal / VBS (DDPS) employees anonymously estimate their **Personal Data (PII) Exposure** and **Function / Division Risk** against publicly reported cybersecurity incidents.

Designed to work identically when opened directly via `file://` or served statically via **GitHub Pages**.

## Repository Structure
- `index.html` — Complete self-contained application (HTML, CSS, inline SVG emblem, `INCIDENTS` catalog, 4-language `I18N` dictionary, scoring engine, 4×4 matrix, tailored defensive checklist, and print CSS).
- `README.md` — User-facing documentation and overview.

## Strict Non-Negotiable Constraints

### 1. Privacy-by-Design & Zero Telemetry
- **Strict CSP:** Keep `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; img-src data:;" />` intact.
- **No external dependencies:** Do **not** add external CDNs, fonts, scripts, stylesheets, images, analytics, or `fetch()` / `XMLHttpRequest` calls. Everything must stay self-contained inside `index.html`.
- **Zero PII & zero storage:** Never collect names, email addresses, AHV/AVS numbers, or exact unit IDs. Never persist user inputs or results to `localStorage`, `sessionStorage`, cookies, or URL parameters—keep all state strictly in memory.

### 2. Defensive / Public-Info Scope Only
- **No leaked data:** Never include, host, link to, or query leaked datasets, darknet sites, breach dumps, or credentials.
- Base all incident entries exclusively on publicly disclosed security incidents and official advisories (e.g., BACS/NCSC, FDPIC/EDÖB, Publica, reputable Swiss news reporting).
- Only reference legitimate defensive verification services (e.g., `ibarry.ch`, `haveibeenpwned.com`, `ncsc.admin.ch`).

### 3. Branding & Swiss Law (WSchG)
- Do **not** replace the header logo with the official Swiss Confederation coat of arms (triangular shield with Swiss cross, in any color including monochrome/black), as it is protected under the Swiss Coat of Arms Protection Act (WSchG).
- Retain the custom inline **4-branch Celtic round shield** SVG (or another clearly non-official graphic).

### 4. Four-Language Parity (`en`, `de`, `fr`, `it`)
- Every `data-i18n` key in HTML, every `INCIDENTS` entry (`year`, `actor`, `name`, `dataTypes`, `summary`, and `evaluate(ctx).reason`), every `buildSummary()` tier, and every `buildActions()` item **must** be populated in all four supported languages: `en`, `de`, `fr`, and `it`.
- Use authentic Swiss federal terminology per language:
  - Department: `VBS` (DE/EN) / `DDPS` (FR/IT)
  - Intelligence: `NDB` (DE/EN) / `SRC` (FR) / `SIC` (IT)
  - IT Office: `BIT` (DE/EN) / `OFIT` (FR) / `UFIT` (IT)
  - Cyber Security: `BACS / NCSC` (DE/EN) / `OFCS` (FR) / `UFCS` (IT)
  - Civil Protection / Sport: `BABS`/`BASPO` (DE) / `OFPP`/`OFSPO` (FR) / `UFPP`/`UFSPO` (IT)
  - Social Security / Clearance: `AHV`/`PSP` (DE/EN) / `AVS`/`CSP` (FR/IT)

## Updating the Incident Catalog
All incidents live in `const INCIDENTS = [...]` inside `<script>` in `index.html`. Each entry follows:

```js
{
  id: "unique_snake_case_id",
  year: { en: "...", de: "...", fr: "...", it: "..." },
  actor: { en: "...", de: "...", fr: "...", it: "..." },
  name: { en: "...", de: "...", fr: "...", it: "..." },
  dataTypes: { en: [...], de: [...], fr: [...], it: [...] },
  summary: { en: "...", de: "...", fr: "...", it: "..." },
  evaluate(ctx) {
    // Return { level: "high"|"possible"|"indirect"|"none", pii: Number, func: Number, reason: { en, de, fr, it } }
  }
}
```

## Verification Checklist
After any edit to `index.html`, run this Node.js validation script to confirm valid JavaScript syntax, complete 4-language `i18n` coverage, and working `INCIDENTS` evaluation logic:

```bash
node -e '
const fs = require("fs");
const html = fs.readFileSync("index.html", "utf8");
const script = html.match(/<script>([\s\S]*?)<\/script>/)[1];
const sandbox = script.replace(/initCatalogPreview\(\);\s*recalculate\(\);\s*$/, "");
const { INCIDENTS, I18N, SUPPORTED_LANGS } = new Function(sandbox + "; return { INCIDENTS, I18N, SUPPORTED_LANGS };")();

const keys = [...new Set([...html.matchAll(/data-i18n="([^"]+)"/g)].map(m => m[1]))];
for (const lang of SUPPORTED_LANGS) {
  const missing = keys.filter(k => !(k in I18N[lang]));
  if (missing.length) throw new Error(`Missing i18n keys for ${lang}: ${missing.join(", ")}`);
}

const sample = { status: "federal_current", division: "ndb", periods: ["2025_2026","2023_2024","2020_2022","pre_2020"], roles: ["sensitive_ops","procurement","sharepoint","lms"], emailReuse: "some", osint: "medium", hygiene: "mixed", hibp: "minor" };
for (const inc of INCIDENTS) {
  const res = inc.evaluate(sample);
  for (const lang of SUPPORTED_LANGS) {
    for (const f of ["year","actor","name","summary"]) {
      if (!inc[f]?.[lang]?.trim()) throw new Error(`Missing ${f}.${lang} in ${inc.id}`);
    }
    if (!inc.dataTypes?.[lang]?.length) throw new Error(`Missing dataTypes.${lang} in ${inc.id}`);
    if (!res.reason?.[lang]?.trim()) throw new Error(`Missing reason.${lang} in ${inc.id}`);
  }
}
console.log(`OK: ${keys.length} i18n keys and ${INCIDENTS.length} incidents verified across ${SUPPORTED_LANGS.join("/")}.`);
'
```
