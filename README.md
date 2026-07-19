# Summer Math Learning Marketplace

This repository is a Codex plugin marketplace containing the **Summer Math Test Coach** plugin.

The plugin generates, administers, and grades Summer Math 1 practice tests by section, module, or assessment group. It includes the verified 128-question study bank and all 44 section titles.

## Marketplace Contents

- First Test / Assessment 1: Modules 1, 2, 3, 4, 5, and 7
- Second Test / Assessment 2: Modules 8 and 9
- Third Test / Assessment 3: Modules 11, 12, and 13

## Publish To GitHub

1. Extract the ZIP.
2. Create a new GitHub repository.
3. Upload the **contents** of the extracted folder to the repository root. Keep the `.agents` folder and its contents.
4. Use `main` as the default branch, or substitute your branch name in the installation command.

The resulting GitHub repository must contain:

```text
.agents/plugins/marketplace.json
plugins/summer-math-test-coach/.codex-plugin/plugin.json
plugins/summer-math-test-coach/skills/generate-math-tests/SKILL.md
```

## Install From The Workspace

Clone or open this repository as a workspace in the ChatGPT desktop app, then restart the app. The app reads repo marketplaces from `.agents/plugins/marketplace.json`. Open the Plugins Directory, select **Summer Math Learning**, and install **Summer Math Test Coach**.

## Install From GitHub In Any Workspace

After publishing, register the marketplace with Codex. Replace `YOUR_GITHUB_USERNAME/YOUR_REPOSITORY` with the GitHub owner and repository name:

```powershell
codex plugin marketplace add YOUR_GITHUB_USERNAME/YOUR_REPOSITORY --ref main
```

Confirm that Codex can see it:

```powershell
codex plugin marketplace list
```

Restart the ChatGPT desktop app. Open the Plugins Directory, choose **Summer Math Learning**, and install **Summer Math Test Coach**. You can also install it from the command line:

```powershell
codex plugin add summer-math-test-coach@summer-math-learning
```

Start a new chat after installation so the plugin skill is loaded.

## Example Prompts

- Give me a 10-question practice test for Section 8.3.
- Quiz me one question at a time for the Second Assessment.
- Create a mixed review for Modules 11, 12, and 13.
- Grade these answers and explain what I missed.

For a private GitHub repository, the installing computer must have Git access to that repository. A public repository is the simplest option for family sharing.
