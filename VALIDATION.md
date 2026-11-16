# Validation report

Checked on **16 November 2026**. This report distinguishes static/package checks from host execution.

## Completed checks

- All eight installable ZIPs match the original website manifest's byte sizes and SHA-256 hashes.
- ZIP integrity/CRC checks pass; no duplicate or unsafe archive paths were found.
- Packaged JSON files parse; every SKILL.md has name/description frontmatter.
- Relative Markdown file links in the packages resolve inside the same archive.
- The source archive was extracted in a temporary directory and its original packaging script reproduced all eight original ZIP hashes and the manifest exactly in the verification environment.
- The offline score calculator passed four valid cases (83%, 100%, 0%, 90%) and rejected three invalid inputs (missing fields, boolean fit, out-of-range fit).
- A targeted scan of text sources found no matching private-key blocks or common GitHub/OpenAI secret-token patterns. This is not a comprehensive security audit.
- Installation documentation was checked against the provider sources linked in INSTALLATION.md.

| Platform | Edition | ZIP entries | Bytes | SHA-256 / CRC |
| --- | --- | ---: | ---: | --- |
| chatgpt | skill | 18 | 46,853 | Pass |
| chatgpt | plugin | 21 | 62,555 | Pass |
| claude | skill | 17 | 46,517 | Pass |
| claude | plugin | 21 | 62,111 | Pass |
| gemini | skill | 15 | 31,280 | Pass |
| gemini | extension | 18 | 47,171 | Pass |
| perplexity | skill | 13 | 30,500 | Pass |
| perplexity | plugin | 14 | 31,272 | Pass |

## Not established by these checks

No new installations were performed in ChatGPT, Claude, Gemini Apps/CLI or Perplexity as part of this GitHub publication. No live job-search acceptance test, provider schema certification, marketplace review, security certification, visa determination or guarantee of model compliance is claimed. Search, map and reminder behavior depends on actual host tools and permissions.

## Source review

The public upload contains only the distribution packages and their package sources plus project documentation. It excludes website deployment credentials, account/session information, support records and personal applicant profiles. Example prompts use placeholders. Existing creator attribution and reuse terms are retained.
