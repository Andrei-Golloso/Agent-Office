# Agent Office for VS Code and GitHub Copilot

This repository connects [Agent Office](https://github.com/GENERAL009/Agent-Office), a free, open-source local dashboard, to GitHub Copilot's agent hooks in VS Code. The hooks report Copilot activity to the office; Agent Office itself does not use an AI model or require an API key.

## Requirements

- VS Code with GitHub Copilot Chat
- A GitHub Copilot account. Copilot Free can be used, subject to its included usage limits.
- Node.js 18 or newer
- A trusted workspace, so VS Code is allowed to run repository hooks

## Set up

Open a terminal at the root of this repository and clone Agent Office into the `Agent-Office` subfolder:

```powershell
git clone https://github.com/GENERAL009/Agent-Office.git Agent-Office
```

The upstream clone is intentionally ignored by Git. The only files tracked by this setup repository are this README, `.gitignore`, and `.github/hooks/agent-office.json`.

Open this repository's root folder in VS Code. In Copilot Chat, select **Copilot** as the session target, then start a new agent session. The `SessionStart` hook starts the local office server; the tool hooks report activity. On first use, start the office and open it in your browser:

```powershell
node Agent-Office/plugin/office/ctl.mjs start --open
```

The office is normally available at <http://127.0.0.1:4777>. If that port is in use, Agent Office selects another available port and prints its URL. The hook configuration uses the Copilot-compatible `SessionStart`, `PreToolUse`, `PostToolUse`, and `Stop` event aliases to pass events to Agent Office's hook script.

To check or stop the server:

```powershell
node Agent-Office/plugin/office/ctl.mjs status
node Agent-Office/plugin/office/ctl.mjs stop
```

## Hooks and privacy

The workspace hook configuration is [`.github/hooks/agent-office.json`](.github/hooks/agent-office.json). VS Code requires a trusted workspace to run repository hooks. Review the hook file and the upstream script before enabling them; the command runs the locally cloned script with Node.js. The server listens on your computer, and the hooks send events to that local server. No Copilot credentials or model API key are configured here.

Copilot Free provides limited chat and agent usage; it is not an unlimited free model. Agent Office adds no separate AI usage or subscription requirement. For Agent Office's full features and troubleshooting, see the [upstream project](https://github.com/GENERAL009/Agent-Office).
