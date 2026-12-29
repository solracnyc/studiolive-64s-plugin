# StudioLive 64 Plugin

**PreSonus StudioLive 64S only** · Community beta **0.1.11** · English & Español

Ask a 64S question and check the answer in the PreSonus manual. Anyone with a compatible app is welcome to try the beta.

**[Download for ChatGPT](downloads/StudioLive-64-Plugin-ChatGPT.zip?raw=true)**  
[Claude Code](docs/Other%20apps.md) · [Other AI apps](docs/Other%20apps.md#another-app-that-accepts-agent-skills)

> **Practice only.** Use made-up examples at home, away from the mixer. AI can give wrong advice even with the plugin selected. Never use it for live sound, equipment changes or emergencies.
>
> **Solo para practicar.** Usa ejemplos ficticios en casa, lejos de la consola. La IA puede equivocarse. Nunca la uses en vivo, para hacer ajustes ni en emergencias.

## Set up ChatGPT on your computer

### 1. Open Plugins

Save the **ChatGPT ZIP** above. Leave it zipped. Sign in at **[chatgpt.com/plugins](https://chatgpt.com/plugins)**. At the top right, choose **Add → Upload plugin archive**. Some accounts show **Add ZIP file**.

![ChatGPT Plugins page with Add at the top right and Upload plugin archive highlighted in the open menu](docs/images/01-plugins.png)

No upload option? [Check your account’s access](https://help.openai.com/en/articles/20001497-troubleshooting-plugins-and-apps-in-chatgpt). Free and Go accounts can browse plugins but cannot use their extensions.

### 2. Add the ZIP

Select **click to upload** and choose `StudioLive-64-Plugin-ChatGPT.zip` from Downloads. If you see a folder instead, save the original ZIP again without unpacking it.

![In the New Plugin window, the arrow points to click to upload](docs/images/02-choose.png)

Check the filename, then choose **Add plugin** at the bottom right.

![The selected ChatGPT ZIP appears above the Add plugin button](docs/images/02-upload.png)

### 3. Connect

Look for **StudioLive 64 Plugin** with **1 skill**. Click **Connect**. Stop if you see an extra app or permission request. The plugin cannot connect to your mixer. ChatGPT can still use its own tools, including web search.

![The plugin name, the Connect button at the top right and the Skills count of 1](docs/images/03-connect.png)

### 4. Check the version

Choose the last example, **Show the plugin version and welcome.** In the new chat, check that **StudioLive 64 Plugin** appears beside your question. If it’s missing, stop. Otherwise send the message and look for **0.1.11**.

![On the connected plugin page, select the last of the three examples to check the version](docs/images/04-example.png)

If the version matches, ask this in the same chat.

> For practice at home, can FlexMix 13 be a Matrix on a 64S?

**Expected answer** — No. Only FlexMixes 17–32 support Matrix mode on the 64S. [Check the PreSonus console manual, §5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

If the version is missing or wrong, or the answer disagrees, stop and [let us know](CONTRIBUTING.md). Turn off the skill under **Settings** when finished. Keep personal details and actual settings out of chat.

[What we tested](docs/Testing.md) · [Safety and privacy](SECURITY.md) · [Beta terms](LICENSE) · [OpenAI’s ZIP instructions](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)

Independent community project. PreSonus, OpenAI and Anthropic have not endorsed it. The manuals stay on the publisher’s site.
