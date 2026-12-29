# StudioLive 64 Plugin for Claude Code and other apps

**Beta 0.1.11 · For the PreSonus StudioLive 64S**  
Use a made-up example at home. Stay away from the mixer. This guide has no hardware connection. Never rely on chat for equipment changes, live sound or an emergency.

## Claude Code

1. Download the [Claude Code ZIP](../downloads/StudioLive-64-Plugin-Claude-Code.zip?raw=true) and unzip it into a new empty folder. Find the folder named `studiolive-64`.
2. From the folder that **contains** `studiolive-64`, start a new session with the command below. This loads the plugin for that session.

```sh
claude --plugin-dir ./studiolive-64
```

3. In Claude Code, try this example.

```text
/studiolive-64:ask For practice at home, can FlexMix 13 be a Matrix on a 64S?
```

For Spanish, try the same command followed by “Para practicar en casa, ¿puedo usar FlexMix 13 como matriz en la 64S?” Decline any extra access or tool request. End the session when you’re done.

[Claude Code plugin instructions](https://code.claude.com/docs/en/plugins) · [About skill commands](https://code.claude.com/docs/en/skills)

## Another app that accepts Agent Skills

Check whether your app supports a folder containing `SKILL.md`. Download the [portable skill](../downloads/StudioLive-64-Skill.zip?raw=true). Follow that app’s own import instructions for a ZIP or an extracted folder. Use it only in an isolated session, never in shared or global skill folders. Choose the skill directly and disable it when finished. The example above works without the slash command.

The skill contains the same reference notes. Other apps may load instructions automatically, process your messages differently or ignore parts of the instructions. Compatibility varies. If you cannot identify the skill or the app asks for additional access, stop.

[Read the skill](../skills/studiolive-64-plugin/SKILL.md) · [Agent Skills specification](https://agentskills.io/specification) · [Return to setup](../README.md)
