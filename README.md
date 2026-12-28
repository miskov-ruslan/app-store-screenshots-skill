# App Store screenshots skill for Claude Code

An agent skill that makes App Store and Google Play screenshots from your app's raw screens and writes the store listing. It works through [StoreLight](https://storelight.dev/en/mcp) and is made by the StoreLight team.

Ask Claude Code:

> Make App Store screenshots for this app

Claude then:

1. finds raw screens in your project or captures them in the iOS Simulator or an Android emulator;
2. tells you the price in credits and waits for your yes;
3. builds the set: headlines, background, device frames;
4. looks at the finished frames and tells you what to fix;
5. if you want, writes the subtitle, description and keywords within store limits and translates everything;
6. saves a ZIP into your project.

## Install

```bash
npx skills add miskov-ruslan/app-store-screenshots-skill
```

This installs the skill into the current project; add `-g` to have it in all projects. The `skills` tool needs Node.js 22.20 or newer. Or copy the folder `skills/storelight-screenshots` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

## Connect StoreLight

The frames are built on the StoreLight server, so the skill needs its MCP server and an API key.

1. Create a key in your [account settings](https://storelight.dev/en/account).
2. Run the command shown next to the key in your terminal.
3. Check it with `claude mcp get storelight`.

Setup for Cursor, VS Code, Codex and Gemini CLI: https://storelight.dev/en/mcp

## What it costs

The skill is free and open source. StoreLight is a paid service with a free plan: 50 credits once, one project, one screenshot size (so one store) and three exports a month. Building a set, writing the listing and translating spend credits. Editing texts, moving frames and previews are free. Both stores from one project and more sizes need Pro. Current prices: https://storelight.dev/en#pricing

## What leaves your computer

The skill sends StoreLight the screenshots you approve with their file paths, the app's name, a short description, and your style wishes and text edits. If you ask for a review check, it also sends yes or no answers about your code. The code itself is not uploaded. StoreLight processes the data with third-party AI models, see the [privacy policy](https://storelight.dev/en/privacy). Use demo data in the screenshots.

## Files

- [`SKILL.md`](skills/storelight-screenshots/SKILL.md): the workflow
- [`references/capture.md`](skills/storelight-screenshots/references/capture.md): clean captures from the iOS Simulator and Android
- [`references/connect.md`](skills/storelight-screenshots/references/connect.md): connecting the MCP server

## License

MIT
