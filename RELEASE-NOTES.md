# Version 2.5.1 — 7 December 2026

- Added TalentLink to the directory for international hiring.
- Added Hibrain.net and UNIJOBS and grouped them with Jobs.ac.kr under academic and research sources.
- Updated the eight platform packages, the package-only source archive and their checksums to match the website distribution.

## Version 2.5.0

Original website distribution: **18 October 2026**.  
GitHub publication preparation: **16 November 2026**.

## Included

Eight unchanged platform packages: ChatGPT skill/plugin, Claude skill/plugin, Gemini Apps skill/CLI extension, and Perplexity Computer skill/plugin. All retain the existing verified-posting workflow, weighted fit scores, readable result cards, separate conditional leads and employment-preparation references.

This publication adds repository documentation, current setup notes, original package checksums, a complete package-source archive and a validation report. It does not change the 2.5.0 skill logic or repackage the eight installation ZIPs.

## Documentation updates

The installation guide uses current provider documentation for Claude's code-execution prerequisite, Gemini's upload flow and activity-setting behavior, and Perplexity's combined plugin/skill upload menu. Older setup text inside a package or on the original website may reflect the October snapshot. Account and workspace controls remain authoritative.

## Provenance

The files were taken from the K-Job for Me site's source checkout at commit `5f778b0a043ed9807c16c3226e62c09454911ee9`, using its `public/downloads/manifest.json` and the eight named 2.5.0 archives. The source archive contains `distributions/source/` and `scripts/package-downloads.py` from that same checkout. It excludes the website application, deployment configuration, Git history and support data.

GitHub publication is separate from submitting a plugin to a provider marketplace. No marketplace approval or cross-platform installation testing is asserted. See [VALIDATION.md](VALIDATION.md).
