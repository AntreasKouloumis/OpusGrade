# OpusGrade

**Built to survive the team.**

Unity packages and agent skills for the builder. Where [LudoGrade](https://github.com/AntreasKouloumis/LudoGrade) checks what the player gets, OpusGrade keeps how the game is built consistent. The agent skills use the open [Agent Skills](https://agentskills.io) format, so they run in Claude Code, Codex, Cursor, GitHub Copilot and other agents that read SKILL.md files. Every Unity package works without an agent.

## Tools

| Tool | What it does | Motto |
|---|---|---|
| [MasonMark](https://github.com/AntreasKouloumis/MasonMark) | Captures your Unity house style as a blueprint, scaffolds new projects from it and flags drift in the Editor and CI. | Every stone, true to the mark. |
| [DailyCarry](https://github.com/AntreasKouloumis/DailyCarry) | Unity toolkit: animation handlers, collections, extensions, 3D layout groups, inspector attributes and editor tools. | Everything you reach for, every project. |

## Install

In Claude Code, add the marketplace once and install MasonMark from it:

```
/plugin marketplace add AntreasKouloumis/OpusGrade
/plugin install masonmark@opusgrade
```

For other agents, install the skill with `npx skills add AntreasKouloumis/MasonMark`. DailyCarry is a Unity package only; its README has the git URL.

## Status

| Tool | Skill | Unity package | State |
|---|---|---|---|
| MasonMark | Yes | Editor, 4 tests | Blueprint format, loader and validator in; drift checks next |
| DailyCarry | No | Runtime and Editor | 2.0.0, used across my own projects |

Made by [Antreas Kouloumis](https://www.antreaskouloumis.com).
