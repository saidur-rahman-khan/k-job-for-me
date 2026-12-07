# Validation report

Version 2.5.1 checked on **7 December 2026**.

## Completed checks

- All eight installable ZIPs match the original website manifest's byte sizes and SHA-256 hashes.
- ZIP integrity/CRC checks pass; no duplicate or unsafe archive paths were found.
- Each package contains the four requested portal URLs in the appropriate source categories.
- The source archive was extracted in a temporary directory and its original packaging script reproduced all eight ZIPs, the manifest and the checksum file byte for byte in the verification environment.

| Platform | Edition | ZIP entries | Bytes | SHA-256 / CRC |
| --- | --- | ---: | ---: | --- |
| chatgpt | plugin | 21 | 62,768 | Pass |
| chatgpt | skill | 18 | 47,067 | Pass |
| claude | plugin | 21 | 62,325 | Pass |
| claude | skill | 17 | 46,731 | Pass |
| gemini | extension | 18 | 47,385 | Pass |
| gemini | skill | 15 | 31,494 | Pass |
| perplexity | plugin | 14 | 31,486 | Pass |
| perplexity | skill | 13 | 30,714 | Pass |

## Not established by these checks

No new installations were performed in ChatGPT, Claude, Gemini Apps/CLI or Perplexity as part of this GitHub publication. No live job-search acceptance test, provider schema certification, marketplace review, security certification, visa determination or guarantee of model compliance is claimed. Search, map and reminder behavior depends on actual host tools and permissions.

## Source review

The public upload contains only the distribution packages and their package sources plus project documentation. It excludes website deployment credentials, account/session information, support records and personal applicant profiles. Example prompts use placeholders. Existing creator attribution and reuse terms are retained.
