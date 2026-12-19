# AgentWatch

[Website](https://susithd.github.io/agentwatch-site/) · [Interactive playground](https://susithd.github.io/agentwatch-site/#playground) · [npm package](https://www.npmjs.com/package/agentwatch-local) · [Meet the creator](https://susithd.github.io/agentwatch-site/#creator)

Review a coding agent’s work across Git repositories before handing it off. AgentWatch shows local edits, overlapping changes and missing checkouts in a single dashboard. Check GitHub on demand, or share a redacted report with an MCP client.

![AgentWatch handoff review showing five changed files in payments-api and one missing checkout](screenshots/dashboard.jpg)

## Try it in a minute

Open the [playground](https://susithd.github.io/agentwatch-site/#playground) to walk through a pull request with sample data. To run the same kind of review on macOS or Ubuntu 24.04, use Node 24.18, npm 11 and Git at `/usr/bin/git`.

```sh
npx agentwatch-local@beta dashboard-demo
```

Open the private URL printed in your terminal. Select **Untracked** and search for `rates` to see which file would be left out of a commit. Press Ctrl+C to stop the demo.

On macOS, the [Homebrew tap](https://github.com/SusithD/homebrew-agentwatch) installs the pinned 0.8.2 beta with Node 24.

```sh
brew tap susithd/agentwatch
brew install susithd/agentwatch/agentwatch
aw dashboard-demo
```

## Platform and version coverage

Use the published beta for local reviews on macOS or Ubuntu 24.04. Native Windows support is limited to disposable demos.

| Platform | 0.8.2 beta |
| --- | --- |
| macOS | Local workspace, session history, dashboard, MCP and disposable demos |
| Ubuntu 24.04 | Local workspace and demos with Git at `/usr/bin/git` and private POSIX storage |
| Native Windows | `demo`, `dashboard-demo` and `serve-demo` with Git for Windows in its default location. Real workspace commands are blocked. |

Open **History** to check the last event from each provider and test the collector without writing to your session history.

## Review your own repositories

```sh
npm install -g agentwatch-local@beta
aw workspace
```

Add trusted checkouts, save your workspace, then select **Review handoff**. Workspaces start private. See the [npm package](https://www.npmjs.com/package/agentwatch-local) for installation and rollback instructions.

## Screenshots

All examples use disposable repositories or simulated pull requests. Select any screenshot to see it at full size.

| Connect a workspace | Inspect an untracked file |
| --- | --- |
| [![Workspace form with a sample Git checkout and a missing repository](screenshots/setup.jpg)](screenshots/setup.jpg) | [![File inspector showing why rates.json will be excluded from the next commit](screenshots/inspection.jpg)](screenshots/inspection.jpg) |

### Review a pull request

The [playground](https://susithd.github.io/agentwatch-site/#playground) lets you stage edits, simulate a push and check how CI changes for a new commit. These actions run in your browser.

[![Sample GitHub and CI panel with three passing checks for the Express checkout pull request](screenshots/playground.jpg)](https://susithd.github.io/agentwatch-site/#playground)

[![Mobile dark theme showing the same file review](screenshots/mobile.jpg)](screenshots/mobile.jpg)

## Beta and licensing

AgentWatch is proprietary beta software by [Susith Deshan Alwis](https://susithd.github.io/agentwatch-site/#creator). Local use is free, including internal work. Redistribution requires written permission. See LICENSE in the npm package.

## Website

The website uses **React, TypeScript and Vite**. React prerenders the page and hydrates the playground in the browser. This repository hosts the generated site and screenshots for GitHub Pages. The component source lives in the private AgentWatch repository. Changes to the generated files are replaced by the next build.

[![AgentWatch homepage](screenshots/website.jpg)](https://susithd.github.io/agentwatch-site/)
