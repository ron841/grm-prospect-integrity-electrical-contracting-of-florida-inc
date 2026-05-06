# Integrity Electrical Contracting of Florida Inc. - Prospect Package

[Design seat. Read this file first.]

## Standing docs (canonical reference, pinned to grm-pipeline commit adc87d19b49d282f6b0b73559501745d049fd294)

> In production, Design reads these from its project knowledge panel. URLs are kept here for human operator inspection.

- https://raw.githubusercontent.com/ron841/grm-pipeline/adc87d19b49d282f6b0b73559501745d049fd294/grm-pipeline-contract.md
- https://raw.githubusercontent.com/ron841/grm-pipeline/adc87d19b49d282f6b0b73559501745d049fd294/grm-design-defaults.md
- https://raw.githubusercontent.com/ron841/grm-pipeline/adc87d19b49d282f6b0b73559501745d049fd294/grm-decisions-ledger.md
- https://raw.githubusercontent.com/ron841/grm-pipeline/adc87d19b49d282f6b0b73559501745d049fd294/grm-lessons.md
- https://raw.githubusercontent.com/ron841/grm-pipeline/adc87d19b49d282f6b0b73559501745d049fd294/categories/contractor-profile.md

## Design seat reads

- https://raw.githubusercontent.com/ron841/grm-prospect-integrity-electrical-contracting-of-florida-inc/main/audit/manifest.json

## Photo manifest summary

- GBP photos: 10
- FB photos: 51
- Customer-attributed: 0
- Total: 61

## Open questions from audit

- **DBA / display name (if different):** [gap]
- **Tagline / slogan:** [gap]
- **Owner full name:** [pending-walkthrough] (FL Division of Corporations registry lookup deferred to v0.3; review-corpus first-name derivation is unreliable without a name lexicon)
- **Owner story signal:** [pending-synthesis]
- **Year founded / years in business:** [pending-walkthrough] (FL Division of Corporations lookup deferred to v0.3)
- **License & insurance status:** [pending-walkthrough]
- **Email:** [gap] *[pending-walkthrough]*
- **Service area:** [pending-synthesis] (derive from review evidence)
- **Emergency / 24-hour service flag:** [pending-walkthrough]
- **Reply rate:** [gap]
- **Recurring openers:** [gap]
- **Voice tone characterization:** [pending-synthesis]
- **Verbatim phrases worth lifting for synthesis:** [pending-synthesis]
- **Reply behavior tag:** [gap]
- **GBP attributes:** [gap]
- **Certifications mentioned in reviews or social:** [pending-synthesis]
- **Awards / recognition:** [pending-synthesis]
- **Source:** [gap]
- **Tagline candidates:** [gap]
- **Owner story signals in bio:** [pending-synthesis]
- **Years in business claims in bio:** [pending-synthesis]
- **Service mentions in bio:** [pending-synthesis]
- **Personality markers:** [pending-synthesis]
- **About text:** [gap]
- **Recent post excerpts:** [pending-extraction] (v0.3)
- **Recurring themes:** [pending-synthesis]
- **Voice tone in posts:** [pending-synthesis]
- **Adjacent FB accounts:** [pending-extraction]
- **Handle / URL:** [verification-deferred] (v0.3)
- **Bio in full:** [verification-deferred]
- **Recent post captions:** [verification-deferred]
- **Extracted from uniforms / vehicles / signage:** [pending-image-review]
- **Proposed palette:** [pending-synthesis]
- **Years on Google (rough):** [pending-synthesis] (derive from earliest review)
- **IG follower count:** [verification-deferred]
- **FB check-in count:** [pending-extraction]
- **Years in business:** [pending-walkthrough]

## Stock seat prompt

```
You are the Design seat in the GRM pipeline. Standing docs are in your project knowledge. Read them in canonical order: pipeline-contract, design-defaults, decisions-ledger, lessons, then the relevant category profile.

Then fetch the prospect manifest at:
https://raw.githubusercontent.com/ron841/grm-prospect-integrity-electrical-contracting-of-florida-inc/main/audit/manifest.json

Follow the manifest's file inventory. Author the full Design pack: synthesis.md, content-inventory.md, slots.md, Home.html, BUILD-DECISIONS.md, and pack-README.md. Forcing-function check must pass before you ship. Every string in content-inventory.md three-state tagged with citation. Every Open Decision in pack-README's Open Decisions table.

Package the deliverable as a downloadable ZIP if your environment supports it. Otherwise output each file as a code block I can copy.
```
