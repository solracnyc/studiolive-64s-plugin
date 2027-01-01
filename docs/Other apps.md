# Claude Code in Terminal and other apps

**StudioLive 64 Plugin · 0.1.14 beta · PreSonus StudioLive 64S only**

Use the Terminal steps below for Claude Code, or go to [other apps](#another-app-that-accepts-agent-skills). For OpenAI’s Codex, use the [Codex guide](Codex.md).

[Using the Claude desktop app? Start here](Claude-app.md) · [Using ChatGPT? Start here](ChatGPT.md)

## Claude Code

You’ll need Claude Code installed. Start in an empty folder away from personal files. If you already see `/studiolive-64:ask`, check the version in step 3. For an older account copy, [upload the new version](Claude-app.md#desktop-app) and open a fresh session. For an older local folder, start at step 1 with a new folder.

1. Download the [Claude Code ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.14/StudioLive-64-Plugin-Claude-Code.zip) and **unzip it** into a new empty folder. Find the folder named `studiolive-64`.
2. Open Terminal in the folder that **contains** `studiolive-64`. On Mac, right-click that parent folder in Finder and look for **Services → New Terminal at Folder**. On Windows, look for **Open in Terminal**. Run this command to load the plugin for one session.

```sh
claude --plugin-dir ./studiolive-64
```

3. If Claude asks whether you trust the folder, check that it’s the one you just created. Stop if unsure. Decline requests for additional access. Inside Claude Code, check the plugin version.

```text
/studiolive-64:ask Show the plugin version and welcome.
```

4. If you see **0.1.14**, try this question.

```text
/studiolive-64:ask Can FlexMix 13 be a Matrix on the 64S?
```

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III SE Consoles — Owner’s Manual, section 5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

For Spanish, use `/studiolive-64:ask ¿Se puede usar FlexMix 13 como matriz en la 64S?`

If the version is still missing or wrong, or the answer disagrees, stop and [let us know](../CONTRIBUTING.md). End the session when finished. If you installed an account copy, disable it separately under **Plugins**.

[Claude Code plugin instructions](https://code.claude.com/docs/en/plugins) · [About skill commands](https://code.claude.com/docs/en/skills)

## Another app that accepts Agent Skills

Check whether your app supports a folder containing `SKILL.md`. Download the [portable skill](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.14/StudioLive-64-Skill.zip). Follow that app’s own import instructions for a ZIP or an extracted folder. Use it only in an isolated session, never in shared or global skill folders. Choose the skill directly and disable it when finished.

Ask **Show the plugin version and welcome.** Look for **0.1.14**. Select the skill again and ask **Can FlexMix 13 be a Matrix on the 64S?** without a slash command. Check the [expected answer and manual](ChatGPT.md#check-it-in-chatgpt).

The skill contains the same reference notes. Other apps may load instructions automatically, process your messages differently or ignore parts of the instructions. We checked the portable file structure only. If you cannot identify the skill or the app asks for additional access, stop.

Keep private information out of chat and leave live changes to the sound lead.

[Read the skill](../skills/studiolive-64-plugin/SKILL.md) · [Agent Skills specification](https://agentskills.io/specification) · [Return to setup](../README.md)
