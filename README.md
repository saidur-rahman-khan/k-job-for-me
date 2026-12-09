![K-Job for Me — A job search that starts with you. Your career in South Korea.](logo.png)

# K-Job for Me

**A job search that starts with you.**

Reusable skills, plugins and a Gemini CLI extension for job research and employment preparation for international students and graduates in South Korea.

Developed and designed by **[Md. Saidur Rahman Khan](https://www.researchgate.net/profile/Md-Saidur-Rahman-Khan)**. An independent research prototype under K-AI PBL, Yeungnam University.

[Website](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/) · [Downloads & setup](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/downloads) · [Installation guide](INSTALLATION.md) · [Examples](EXAMPLES.md) · [Support](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/support)

## Install on ChatGPT

K-Job for Me is available in the OpenAI Plugin Store. [Install K-Job for Me on ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0068fc3d188191b73f7f1d3c36628d?search=k-job).

## Download an edition

**Package version: 2.5.1 · Released 7 December 2026**  
This update adds TalentLink for international hiring and groups Hibrain.net, UNIJOBS and Jobs.ac.kr under academic and research sources.

Choose **one edition per assistant**. A plugin bundles the career skill; you do not also need its standalone skill. These are the original website ZIPs, with unchanged bytes and SHA-256 checksums.

| Assistant | Standalone skill | Plugin / extension | Intended host |
| --- | --- | --- | --- |
| ChatGPT | [Download skill](k-job-for-me-chatgpt-skill-2.5.1.zip?raw=true) | [Download plugin](k-job-for-me-chatgpt-plugin-2.5.1.zip?raw=true) | Eligible ChatGPT surface/workspace with upload access |
| Claude | [Download skill](k-job-for-me-claude-skill-2.5.1.zip?raw=true) | [Download plugin](k-job-for-me-claude-plugin-2.5.1.zip?raw=true) | Claude skills or custom plugins, subject to account controls |
| Gemini | [Download Apps skill](k-job-for-me-gemini-skill-2.5.1.zip?raw=true) | [Download CLI extension](k-job-for-me-gemini-extension-2.5.1.zip?raw=true) | Skill: Gemini Apps; extension: Gemini CLI |
| Perplexity | [Download Computer skill](k-job-for-me-perplexity-skill-2.5.1.zip?raw=true) | [Download Computer plugin](k-job-for-me-perplexity-plugin-2.5.1.zip?raw=true) | Perplexity Computer; not ordinary Search |

If GitHub shows a file page, use its **Download raw file** control. **Code → Download ZIP** downloads the whole repository; that ZIP is not an installable skill or plugin. This repository is a distribution hub, not a single plugin or marketplace: use the individual packages above rather than importing the repository URL as a plugin.

## What the workflow covers

- Research current vacancies, open individual postings and distinguish verified-open matches from conditional or unverified leads.
- Rank profile fit with auditable Match % scores and evidence links; show stated salary, deadline, job type, fit reasons and important barriers.
- Prepare truthful CVs, cover letters, interview practice, portfolios and offer comparisons.
- Explain Korean job terminology and check current official sources for work-permission questions.
- Offer one combined interactive workplace map and 7-, 3- and 1-day deadline reminders **only when compatible, authorized host tools are available**.

These describe the instructions in the packages, not a guarantee that every model will follow them perfectly. A match score measures profile alignment; it is not a probability of hiring or proof of legal work authorization. The workflow does not submit applications or contact employers.

## Start using it

1. Install K-Job for Me on ChatGPT from the store link above, or download the edition for your assistant and follow [INSTALLATION.md](INSTALLATION.md).
2. Prepare your profile on the [website](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/) or use the editable template in [EXAMPLES.md](EXAMPLES.md).
3. Enable available web search / grounding for current postings, select K-Job for Me where offered, and send your profile with a job-search request.
4. Check original postings and confirm uncertain requirements before applying yourself.

The manual downloads require no K-Job API key or publisher-hosted MCP server. Your assistant's subscription, quotas, tools and permissions still apply. Downloads do not enable unavailable tools or automatically connect accounts. ChatGPT and Claude packages include a small optional offline Python score calculator; Gemini and Perplexity packages contain no executable scripts.

## Inspect, adapt and verify

- [Source archive](k-job-for-me-source-2.5.1.zip?raw=true): the platform-specific instruction sources, references, package metadata, relevant assets and original packaging script. Extract to inspect or adapt; it is not an installer.
- [Package manifest](manifest.json): filenames, versions, sizes and hashes of all eight installable packages.
- [SHA256SUMS.txt](SHA256SUMS.txt): original website checksums for the installable ZIPs.
- [SOURCE-SHA256SUMS.txt](SOURCE-SHA256SUMS.txt): checksum of the separately prepared source archive.
- [VALIDATION.md](VALIDATION.md): checks performed and testing limits.
- [RELEASE-NOTES.md](RELEASE-NOTES.md): provenance and GitHub publication notes.
- [NOTICE.md](NOTICE.md): creator attribution and existing reuse terms.

Linux: run `sha256sum -c SHA256SUMS.txt` from the directory containing all eight ZIPs. On macOS use `shasum -a 256 -c SHA256SUMS.txt`. On Windows PowerShell use `Get-FileHash .\k-job-for-me-chatgpt-skill-2.5.1.zip -Algorithm SHA256` and compare the value with the manifest.

## Limitations and privacy

This is an independent project, not an employment agency or immigration authority, and is not affiliated with OpenAI, Anthropic, Google or Perplexity. The marketplace listing applies to the ChatGPT store edition. No cross-platform installation or live end-to-end job-search test is claimed by this release.

Only share the profile details necessary for your request. Do not include passport/ARC numbers, passwords, verification codes or banking information. Prompts, browsing queries, attachments and optional connected-tool actions are processed under the policies of your assistant and the services you use. Public GitHub issues should contain only non-sensitive bug reports.

[Project privacy policy](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/privacy) · [Project terms](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/terms) · [Support portal](https://k-job-for-me.k-ai-pbl-0481.chatgpt.site/support)
