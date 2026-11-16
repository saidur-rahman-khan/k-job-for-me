# Installation and updates

Reviewed against the linked provider documentation on **16 November 2026**. Package contents remain version **2.5.0**, dated **18 October 2026**. Account availability, labels and administrative controls can change; follow your host's current official instructions if they differ.

Download one individual platform ZIP from [README.md](README.md). Do not upload this repository's source archive or GitHub's whole-repository ZIP. Installing both the standalone skill and bundled plugin is normally unnecessary.

## ChatGPT

### Standalone skill

Where your ChatGPT account exposes uploads, open **Plugins → Skills → Create → Upload from your computer**, select the ChatGPT skill ZIP and complete the scan/review. Select the installed skill when starting a conversation. Other supported surfaces may expose a separate Skills sidebar; standalone-skill availability is surface-dependent.

### Plugin

An eligible workspace owner or administrator with upload access can use **Admin console → select workspace → Plugins → Add → Upload plugin**. Upload the ChatGPT plugin ZIP and complete the displayed review. Make it available through the workspace's existing controls, then select or @ mention it in a fresh conversation.

For an existing manually uploaded plugin, use **Upload new version** if offered. Source-managed plugins must be updated through their source. If the upload controls are absent, check workspace permissions; downloading the file cannot unlock them.

Sources: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), [Build skills](https://learn.chatgpt.com/docs/build-skills), [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

## Claude

### Standalone skill

Enable **Code execution and file creation** (called **Create and edit files** in some layouts). For managed accounts, the relevant organization permissions must also be enabled. Open **Customize → Skills → + → Create skill → Upload a skill**. Upload the Claude skill ZIP, retaining its `k-job-for-me` folder, and enable it.

### Plugin

Open **Customize → Plugins** and use the custom-plugin upload control for the Claude plugin ZIP. Review and add it. Invoke its skill using the `/` or `+` menu when offered. Account/organization restrictions can apply.

Enable available web search for live vacancies. The bundled arithmetic helper is optional to the workflow, but Claude's skill-host feature itself currently requires code execution/file creation. Replace or update an installed edition using the available host control and avoid duplicate enabled copies.

Sources: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

## Gemini Apps skill

Use the **Gemini skill** ZIP, not the CLI extension. On Gemini web/Mac, open **Customize → Skills → Create → Upload** (Customize may be under More). Upload the ZIP with `SKILL.md` in its main folder, review the files and select **Create**. Ask Gemini to use K-Job for Me with your profile and available search/grounding tools.

Current guidance requires being 18 or older and signing in. Skills can work with Keep Activity off, but services such as connected Google Calendar or Drive require their applicable activity and access settings. This package contains instructions/references, not executable scripts. Use the existing skill's replacement control for updates when available.

Source: [Create & manage skills for Gemini Apps](https://support.google.com/gemini/answer/17094296).

## Gemini CLI extension

This package is for the terminal application, not Gemini Apps. Install and sign in to Gemini CLI through its official documentation, then:

1. Extract `k-job-for-me-gemini-extension-2.5.0.zip`.
2. Keep the resulting `k-job-for-me` folder intact.
3. From its parent directory, run in your terminal:

```sh
gemini extensions install ./k-job-for-me
```

Review the prompt, restart the CLI session, and check `/extensions list`. Ask it to use K-Job for Me with your profile. Run installation commands in the terminal, outside the interactive Gemini prompt.

For a later release, replace the original local source folder and run `gemini extensions update k-job-for-me`, then restart. Keep the source folder available. This repository root is not a Gemini extension; install the extracted platform folder.

Source: [Gemini CLI extension reference](https://geminicli.com/docs/extensions/reference/).

## Perplexity Computer

Both editions require a plan that includes **Computer** and any necessary organization upload permissions. They do not install into ordinary Perplexity Search.

- **Skill:** upload `k-job-for-me-perplexity-skill-2.5.0.zip`, which has `SKILL.md` at its root.
- **Plugin:** upload `k-job-for-me-perplexity-plugin-2.5.0.zip`, which has `plugin.json` and a bundled `skills/k-job-for-me` directory.

In Computer, open **Plugins → Add custom → Upload plugin or skill**. Upload the chosen ZIP and confirm K-Job for Me appears under Installed and is enabled. If Plugins is not yet available, the standalone skill can use **Customize → Skills → Create skill → Upload skill**. No remote connector is bundled. Start a Computer task and explicitly ask it to use K-Job for Me.

Use the installed item's replacement/update control when available; otherwise replace the old copy through the host's supported flow. Although Perplexity supports some GitHub imports, this repository root is a multi-platform download hub, so use the individual ZIP here.

Sources: [Computer Skills](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills), [Custom plugins](https://www.perplexity.ai/help-center/en/articles/2026100802-create-or-upload-a-custom-plugin).

## Check the result

Confirm the installed item has the right name and intended platform, start a fresh conversation/task, and use an [example prompt](EXAMPLES.md). Current jobs require working search and access to individual posting pages. If retrieval is unavailable, the workflow should state that no current vacancies were verified instead of inventing results. Maps and reminders additionally require appropriate host tools and permissions.
