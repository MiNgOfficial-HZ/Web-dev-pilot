<p align="center">
  <img src="assets/readme-banner.svg" alt="Web Dev Pilot — From your first idea to a working website" width="100%">
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/start-beginner_friendly-b9e87b?style=flat-square&amp;labelColor=202832" alt="Beginner friendly"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/type-agent_skill-9bc5f0?style=flat-square&amp;labelColor=202832" alt="Agent skill"></a>
  <a href="scripts/"><img src="https://img.shields.io/badge/python-3.10%2B-e7cf98?style=flat-square&amp;labelColor=202832" alt="Python 3.10+"></a>
  <a href="references/greenfield.md"><img src="https://img.shields.io/badge/workflow-idea_to_launch-c0b0ef?style=flat-square&amp;labelColor=202832" alt="Idea to launch"></a>
</p>

<p align="center">
  <a href="https://github.com/MiNgOfficial-HZ/Web-dev-pilot/graphs/contributors"><img src="https://img.shields.io/github/contributors/MiNgOfficial-HZ/Web-dev-pilot?style=flat-square&amp;labelColor=202832&amp;color=b9e87b" alt="Contributors"></a>
  <a href="https://github.com/MiNgOfficial-HZ/Web-dev-pilot/commits/main/"><img src="https://img.shields.io/github/last-commit/MiNgOfficial-HZ/Web-dev-pilot?style=flat-square&amp;labelColor=202832&amp;color=9bc5f0" alt="Last commit"></a>
  <a href="https://github.com/MiNgOfficial-HZ/Web-dev-pilot/issues"><img src="https://img.shields.io/github/issues/MiNgOfficial-HZ/Web-dev-pilot?style=flat-square&amp;labelColor=202832&amp;color=e7cf98" alt="Open issues"></a>
  <a href="#copyright"><img src="https://img.shields.io/badge/license-not_specified-abb7c4?style=flat-square&amp;labelColor=202832" alt="License not specified"></a>
  <a href="NOTICE.md"><img src="https://img.shields.io/badge/copyright-all_rights_reserved-c0b0ef?style=flat-square&amp;labelColor=202832" alt="Copyright — all rights reserved"></a>
</p>

<p align="center">
  <strong>You bring the idea. Your AI assistant helps build the website.</strong><br>
  Plan the pages, write the code, review the preview, and publish with guidance at every step.
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp; / &nbsp;
  <a href="安装与使用.md">中文安装指南</a> &nbsp; / &nbsp;
  <a href="#inside-the-toolkit">Explore the toolkit</a>
</p>

---

## A starting point for your next website

No repository yet? Start with an idea. Already have a project? Point the assistant at your code and describe what needs to change.

| Start from zero | Improve an existing site | Take it live |
| :--- | :--- | :--- |
| Define the audience, pages, features, and visual direction. | Add features, investigate bugs, and connect external services. | Review the preview, configure hosting, and check the published result. |
| Create a working first version with a suitable stack. | Preserve existing work and verify affected behavior. | Keep release records and recovery steps. |

## Quick start

**01 — Get the skill**

Download this repository with **Code → Download ZIP**, then extract it. Open the extracted folder in a terminal and run:

```powershell
python scripts/install.py --skills-dir "$env:USERPROFILE\.codex\skills"
```

This example installs into Codex on Windows. Other clients use their own supported skills directories. The installer keeps existing installations intact; see the [installation guide](安装与使用.md).

**02 — Open your AI coding assistant**

Refresh its skill list or restart the client, then invoke `$web-dev-pilot`.

**03 — Describe what you want**

> hello, MAYDAY!

> Use `$web-dev-pilot` to help me build a website. I have no repository and don't know how to code. Ask me the questions needed, make a working first version, show me a preview, then guide me through publishing it.

For an existing project:

> Use `$web-dev-pilot` to update my website at [path or repository URL]. Implement [goal], verify the result, and show me a preview before publishing.

More examples: [starter prompts](assets/start-prompts.md).

## From idea to a working site

| Step | What the assistant helps you do | What you get |
| :--- | :--- | :--- |
| **Discover** | Clarify purpose and essential features. | A focused project brief. |
| **Build** | Create or update the project. | Working source code. |
| **Verify** | Check behavior and inspect the real interface. | Results and preview evidence. |
| **Publish** | Follow your authorization and configure hosting. | A deployed site when access is ready. |
| **Continue** | Save decisions, progress, and remaining work. | A handoff for the next session. |

You complete sign-in, identity verification, purchases, and service agreements when required. The assistant explains the current step and continues once it is complete.

## Inside the toolkit

| Resource | Purpose |
| :--- | :--- |
| [SKILL.md](SKILL.md) | The assistant's instructions and workflow. |
| [Greenfield guide](references/greenfield.md) | Start without code, a repository, or a domain. |
| [Development guide](references/development.md) | Work with pages, accounts, and existing projects. |
| [Regression guide](references/regressions.md) | Check content sync, exports, and error reporting. |
| [External services](references/services.md) | Integrate payments, domain email, booking links, and licensed assets. |
| [Release guide](references/release.md) | Review, publish, verify, and recover. |
| [Project templates](assets/) | Briefs, acceptance records, handoffs, and sample content. |

<details>
<summary><strong>Automation scripts</strong> — inventory, checkpoints, checks, and installation</summary>

| Script | What it does |
| :--- | :--- |
| `project_probe.py` | Reads a project inventory and identifies empty directories. |
| `task_state.py` | Saves and reads task progress. |
| `http_check.py` | Checks an explicitly supplied HTTP(S) page. |
| `install.py` | Installs into a specified skills directory. |
| `test_tools.py` | Runs offline checks in temporary directories. |

Python **3.10+** is required. Scripts use the standard library, with no pip dependencies.

```shell
python scripts/test_tools.py
```

</details>

## What you need

Use an AI coding assistant with access to your project files and a terminal. Browser and service connections are needed for visual checks and publishing. The host environment supplies those capabilities.

Project details belong in your own task records.

## Contributors

Thanks to everyone who helps improve the skill, documentation, and tooling. See the [contributor history](https://github.com/MiNgOfficial-HZ/Web-dev-pilot/graphs/contributors) for the current list and individual contributions.

## Copyright

Copyright © 2026 Web Dev Pilot contributors. All rights reserved by the respective copyright holders.

This repository currently has no project-wide license. See [NOTICE.md](NOTICE.md) for the copyright notice and third-party service acknowledgements.

