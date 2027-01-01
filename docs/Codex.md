# StudioLive 64 Plugin for Codex

[Choose another app](../README.md#get-started) · [What we tested](Testing.md#command-line-checks)

Use the same 64S guide in a Codex task or in Terminal. Pick one of the two options below.

## Desktop

1. [Add the ChatGPT ZIP on the web](ChatGPT.md#web-setup). If you have an older copy, use **Upload new version** in those steps. Skip this step only if **0.2.0** is already connected to this account and workspace.
2. In a new Codex task in the ChatGPT desktop app, look for **Sources → Use plugins**. Search for **StudioLive 64 Plugin** and select it.
3. Send **Show the plugin version and welcome.** Look for **0.2.0**. Select the plugin again and ask **Can FlexMix 13 be a Matrix on the 64S?** [Check the answer](#expected-answer).

This route follows [OpenAI’s instructions for supported Codex tasks](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt). We tested the command line. We haven’t tested this desktop route. If the menu or plugin is missing, [use ChatGPT in a browser](ChatGPT.md#web-setup) or follow the Terminal steps.

## Terminal

If you already use the Codex CLI, you can load the skill in one dedicated folder. This is the layout we tested on Mac.

1. [Download the ChatGPT ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.2.0/StudioLive-64-Plugin-ChatGPT.zip). **Unzip it for this method.** Open the extracted folder that contains `plugin.json` and `skills`.
2. Open Terminal in that folder. These commands create a new folder, copy the skill with its settings and license and start Codex there. If `64S-demo` already exists, start with a fresh copy of the extracted folder.

```sh
mkdir 64S-demo &&
  mkdir -p 64S-demo/.agents/skills &&
  cp LICENSE 64S-demo/ &&
  cp -R skills/studiolive-64-plugin 64S-demo/.agents/skills/ &&
  codex --cd 64S-demo --sandbox read-only
```

3. If Codex asks which folder to trust, confirm the path ends in the new `64S-demo` folder. Inside **Codex**, type `$` and select `studiolive-64-plugin`. If it’s missing, check `/skills`. Stop if you cannot select it.
4. Send the following messages one at a time, selecting the skill each time. Look for **0.2.0** in the first reply before sending the second.

```text
$studiolive-64-plugin Show the plugin version and welcome.
```

```text
$studiolive-64-plugin Can FlexMix 13 be a Matrix on the 64S?
```

## Expected answer

**No.** On the 64S, only FlexMixes 17–32 support Matrix mode. [PreSonus StudioLive Series III SE Consoles — Owner’s Manual](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38) · Section 5.4 · PDF page 38, printed page 34.

Keep personal details private and decline requests for additional access. In a session with image input, you can attach a close-up of a mixer control and ask what it does. The plugin has no live connection to your mixer. If either reply is wrong, [tell us what happened](../CONTRIBUTING.md). When you’re done, close the session. This copy stays in `64S-demo`. You can remove the folder after checking it contains nothing you need.

[OpenAI’s guide to local skills](https://developers.openai.com/codex/skills/) · [Back to setup](../README.md#get-started)
