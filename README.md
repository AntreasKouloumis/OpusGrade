<p align="center"><img src=".github/icon.png" width="96" alt="OpusGrade"></p>

# OpusGrade

**Built to survive the team.**

Unity packages, agent skills and desktop apps for the builder. Where [LudoGrade](https://github.com/AntreasKouloumis/LudoGrade) checks what the player gets, OpusGrade keeps how the game is built consistent, and keeps the builder's own desk in order. The agent skills use the open [Agent Skills](https://agentskills.io) format, so they run in Claude Code, Codex, Cursor, GitHub Copilot and other agents that read SKILL.md files. Every Unity package works without an agent.

## Tools

| Tool | What it does | Motto |
|---|---|---|
| [MasonMark](https://github.com/AntreasKouloumis/MasonMark) | Captures your Unity house style as a blueprint, scaffolds new projects from it and flags drift in the Editor and CI. | Every stone, true to the mark. |
| [DailyCarry](https://github.com/AntreasKouloumis/DailyCarry) | Unity toolkit: Echo logging, animation handlers, collections, extensions, 3D layout groups, inspector attributes and editor tools. | Everything you reach for, every project. |
| [LaunchWick](https://github.com/AntreasKouloumis/LaunchWick) | A small always-on-top Windows panel that opens, commits, discards, publishes and deploys every project in a folder. | Every project, one spark from launch. |
| [RibbonFeed](https://github.com/AntreasKouloumis/RibbonFeed) | A slim always-on-top Windows news ribbon that scrolls headlines from your RSS feeds along the edge of the screen. | Stay in the loop without leaving your work. |

## Install

In Claude Code, add the marketplace once and install MasonMark from it:

```
/plugin marketplace add AntreasKouloumis/OpusGrade
/plugin install masonmark@opusgrade
```

For other agents, install the skill with `npx skills add AntreasKouloumis/MasonMark`. DailyCarry is a Unity package only; its README has the git URL. LaunchWick and RibbonFeed are Windows apps: download the exe from each one's Releases page.

## Status

| Tool | Skill | Form | State |
|---|---|---|---|
| MasonMark | Yes | Unity Editor package, 15 tests | 0.3.0: blueprint, drift checks in the Editor and CI; scaffolding in the next release |
| DailyCarry | No | Unity package, Runtime and Editor | 2.1.0, with the Echo logger; used across my own projects |
| LaunchWick | No | Windows app | 0.3.16 |
| RibbonFeed | No | Windows app | 0.2.5 |

## License

MIT. Made by [Antreas Kouloumis](https://www.antreaskouloumis.com).
