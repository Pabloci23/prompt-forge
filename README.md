<p align="center"><img src="assets/banner.svg" alt="prompt-forge" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-34d399?style=flat-square"></a>
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-7c5cff?style=flat-square">
  <img alt="Thorough interview" src="https://img.shields.io/badge/interview-thorough-22d3ee?style=flat-square">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-f472b6?style=flat-square"></a>
</p>

**A thin prompt makes your AI agent guess. This skill interviews you, researches your project, and hands back one complete prompt that removes the guessing.**

Start a chat with `/prompt-forge`, describe what you want in your own words, and answer a few rounds of questions. You get a ready-to-paste prompt with context, goals, a step-by-step plan, the right skills, verification and risks. The skill never does the job itself.

## What changes

<p align="center"><img src="assets/before-after.svg" alt="Without prompt-forge the agent guesses. With it, the agent gets a complete brief." width="100%"></p>

## How it works

<p align="center"><img src="assets/flow.svg" alt="Research, interview, write, check" width="100%"></p>

- **Researches first.** It reads your project files and, if you have a memory tool, your earlier decisions, so questions stay sharp.
- **Interviews thoroughly.** Rounds of 3-4 questions with concrete options. Light, standard and thorough modes. Extra questions for code, infrastructure, 3D printing, writing and research.
- **Writes a real brief.** Task, context, done-criteria, scope, plan, skills, deliverable, verification, risks, open assumptions.
- **Safe by default.** It strips passwords, tokens and keys, and writes where to fetch them instead.
- **Checks its own work.** A quality checklist runs before delivery. You get a full and a short version, plus advice on whether to start a new chat.

## Install

```bash
git clone https://github.com/Pabloci23/prompt-forge ~/.claude/skills/prompt-forge
```

Restart Claude Code, then type `/prompt-forge` and describe your goal.

## Make it better

The skill is one markdown file. Sharpen the questions, add a domain checklist, tighten the template, then open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and ideas are just as welcome.

## Files

| File | What it is |
|---|---|
| [SKILL.md](SKILL.md) | The skill and all its rules |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to improve it |
| [assets/](assets) | Images used in this README |

## License

[MIT](LICENSE)
