# Claude Code in Terminal and other apps

**StudioLive 64 Plugin · 0.1.11 beta · PreSonus StudioLive 64S only**

Practice at home with made-up examples, away from the mixer. Never use chat for live sound, equipment changes or emergencies. Keep personal details and real settings out of chat. Decline any request for extra access.

[Using the Claude desktop app? Start here](Claude-app.md) · [Using ChatGPT? Start here](ChatGPT.md)

## Claude Code

You’ll need Claude Code installed. Start in an empty folder away from personal files. If you already see `/studiolive-64:ask` in a fresh Claude Code session, skip to step 3.

1. Download the [Claude Code ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.11/StudioLive-64-Plugin-Claude-Code.zip) and **unzip it** into a new empty folder. Find the folder named `studiolive-64`.
2. Open Terminal in the folder that **contains** `studiolive-64`. On Mac, right-click that parent folder in Finder and look for **Services → New Terminal at Folder**. On Windows, look for **Open in Terminal**. Run this command to load the plugin for one session.

```sh
claude --plugin-dir ./studiolive-64
```

3. If Claude asks whether you trust the folder, check that it’s the one you just created. Stop if unsure. Inside Claude Code, check the plugin version.

```text
/studiolive-64:ask Show the plugin version and welcome.
```

4. If you see **0.1.11**, try the practice question.

```text
/studiolive-64:ask For practice at home, can FlexMix 13 be a Matrix on a 64S?
```

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III Console Mixers manual, §5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

For Spanish, use `/studiolive-64:ask Para practicar en casa, ¿puedo usar FlexMix 13 como matriz en la 64S?`

If the version is missing or wrong, or the answer disagrees, stop and [let us know](../CONTRIBUTING.md). End the session when finished. If you installed an account copy, disable it separately under **Plugins**.

[Claude Code plugin instructions](https://code.claude.com/docs/en/plugins) · [About skill commands](https://code.claude.com/docs/en/skills)

## Another app that accepts Agent Skills

Check whether your app supports a folder containing `SKILL.md`. Download the [portable skill](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.11/StudioLive-64-Skill.zip). Follow that app’s own import instructions for a ZIP or an extracted folder. Use it only in an isolated session, never in shared or global skill folders. Choose the skill directly and disable it when finished.

Ask **Show the plugin version and welcome.** Look for **0.1.11**. Select the skill again and ask **For practice at home, can FlexMix 13 be a Matrix on a 64S?** without a slash command. Check the [expected answer and manual](../README.md#try-it-after-setup).

The skill contains the same reference notes. Other apps may load instructions automatically, process your messages differently or ignore parts of the instructions. We checked the portable file structure only. If you cannot identify the skill or the app asks for additional access, stop.

[Read the skill](../skills/studiolive-64-plugin/SKILL.md) · [Agent Skills specification](https://agentskills.io/specification) · [Return to setup](../README.md)
