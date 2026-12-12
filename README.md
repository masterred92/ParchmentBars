<p align="center"><img src="media/logo.png" alt="Parchment Bars logo" width="200"></p>

# Parchment Bars (WoW: Forever) v1.0.1

[![MasterRed](https://img.shields.io/badge/MasterRed-Play%20smarter%20%7C%20Know%20more-DB353A?labelColor=141416)](https://github.com/masterred92) ![Independent developer](https://img.shields.io/badge/Independent-Developer-E7E7EA?labelColor=141416)

**Give BigWigs timer bars an aged parchment appearance using game textures.**

[Explore the MasterRed addon collection](https://github.com/masterred92)


[![Tests](https://github.com/masterred92/ParchmentBars/actions/workflows/tests.yml/badge.svg)](https://github.com/masterred92/ParchmentBars/actions/workflows/tests.yml) [![WoW: Forever](https://img.shields.io/badge/WoW%3A%20Forever-Interface%2016001-c8a165)](https://github.com/masterred92/ParchmentBars/blob/main/ParchmentBars.toc) [![Release](https://img.shields.io/github/v/release/masterred92/ParchmentBars?label=release)](https://github.com/masterred92/ParchmentBars/releases) [![License: MIT](https://img.shields.io/github/license/masterred92/ParchmentBars)](https://github.com/masterred92/ParchmentBars/blob/main/LICENSE)

BigWigs timers, on paper. **Parchment Bars** adds an **Old Parchment** style to BigWigs: each bar sits on aged parchment in a tooltip-style border, the fill is softened so it reads like ink, and the text is dark ink.

- **Pick it** in BigWigs > Bars > Style > *Old Parchment*.
- **Keeps your setup:** your bar colours, texture, font and size are unchanged. The style only adds the paper, the border and the ink.
- **Nothing bundled:** it uses the parchment and border textures that are already in the WoW: Forever client.
- Try it with `/localbar 20 Ink drying`.

<p align="center"><img src="media/screenshots/banner.png" alt="Parchment Bars preview" width="560"></p>
<p align="center"><img src="media/screenshots/mockup-bars.png" alt="Parchment Bars preview" width="560"></p>

**Needs:** Required for anything to show: [BigWigs](https://www.curseforge.com/wow/addons/big-wigs).

## Download
- **CurseForge:** https://www.curseforge.com/wow/addons/parchment-bars. Author: [MasterRed92](https://www.curseforge.com/members/masterred/projects).
- **Wago Addons:** link coming as soon as the project is live.
- **GitHub:** [Releases](https://github.com/masterred92/ParchmentBars/releases) · [Issues](https://github.com/masterred92/ParchmentBars/issues)
- **More by Kenny:** [BRBoss](https://github.com/masterred92/BRBoss) · [GruntCount](https://github.com/masterred92/GruntCount) · [all WoW: Forever addons](https://github.com/masterred92/wow-forever-addons)

## Commands
`/parchment` shows where to pick the style.

## Install
Put the `ParchmentBars` folder in `World of Warcraft\_forever_\Interface\AddOns\` and restart the game or `/reload`.

## In-game test checklist (launch day)
1. Listed in AddOns with its icon.
2. BigWigs > Bars > Style lists 'Old Parchment'. Pick it, then `/localbar 20 test`: the bar has a parchment background and border, and dark text that's readable on your bar colour.
3. Emphasized bars and bars that end early don't leave an empty parchment frame behind.
4. Switch back to another style: bars look normal again.

## Licence
MIT. Written from scratch; no code copied from other addons. Free, no paid features. It doesn't automate gameplay: everything it does is a reaction you can see or something you typed.

## Development
`tests/run.sh [path-to-wow-ui-source-forever]` runs `luac -p`, luacheck, the mock-client tests and (with a path) an API check against Blizzard's Forever UI source and the host addons' source. GitHub Actions runs the tests on every push. The release workflow is a manual dry run that builds the zip with [BigWigsMods/packager](https://github.com/BigWigsMods/packager); publishing is switched off until the Wago project ID is added (see the comments in `.github/workflows/release.yml`).

## More from MasterRed

- [Grunt Count](https://github.com/masterred92/GruntCount)
- [BRBoss](https://github.com/masterred92/BRBoss)
