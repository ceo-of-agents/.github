<p align="center">
  <img src="assets/banner.png" width="100%" alt="ceo-of-agents. You're the CEO. Your agents are the company. A chief of staff and your departments, in one git repo you own. On the right, an org chart drawn in points of light: you at the top in violet, the chief of staff below in teal, then four departments whose work lands as commits on one teal git line.">
</p>

<p align="center">
  A chief of staff and one agent per department, running in Claude Code and working from one git repo you own.
  You decide. They frame, route, record and build, and stop for your OK before anything important.
</p>

## What it is

- **A chief of staff.** You talk in plain language. It frames the ask, routes it to the right department and records every decision in git.
- **One agent per department.** Engineering, design, legal, finance or your own, each with a charter and only the tools it needs.
- **Approval gates.** Anything public, paid or irreversible waits for your explicit OK.

## Repositories

| Repository | What it is |
|---|---|
| [ceo-of-agents-core](https://github.com/ceo-of-agents/ceo-of-agents-core) | The Claude Code plugin: chief of staff, departments, approval gates. Start here. |
| [ceo-of-agents-desktop](https://github.com/ceo-of-agents/ceo-of-agents-desktop) | The desktop app for Mac and Windows (Windows is early): chat with your chief of staff and see what waits on you, on your own Claude Code. |
| [design-system](https://github.com/ceo-of-agents/design-system) | The design system: tokens, fonts and React components shared by the app and the website, documented in Storybook. Work in progress. |
| [ceo-of-agents.github.io](https://github.com/ceo-of-agents/ceo-of-agents.github.io) | The website and download page, live at [ceo-of-agents.github.io](https://ceo-of-agents.github.io/). |

## Get started

1. Install the plugin in Claude Code:

   ```
   /plugin marketplace add ceo-of-agents/ceo-of-agents-core
   /plugin install ceo-of-agents@ceo-of-agents
   ```

2. In an empty folder, run `/ceo-of-agents:init-fleet` and answer the questions.
3. Optional, on a Mac or on Windows 10/11 (early): [download the app](https://github.com/ceo-of-agents/ceo-of-agents-desktop/releases/latest) and open the org you just set up. The Windows installer is not signed yet: if SmartScreen warns, choose More info, then Run anyway.

Full guide in the [plugin README](https://github.com/ceo-of-agents/ceo-of-agents-core#readme).

---

<sub>An independent open-source project, not affiliated with Anthropic. "Claude Code" names the tool it runs in.</sub>
