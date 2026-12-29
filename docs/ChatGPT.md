# ChatGPT · StudioLive 64 Plugin

**64S only · Beta 0.1.11** · [Web setup](#web-setup) · [Phone](#phone) · [Different app](../README.md)

Practice at home with made-up examples, away from the mixer. Never use chat for live sound, equipment changes or emergencies. Keep personal details and real settings out of chat. Decline any request for extra access.

## Desktop app

**We tested the web version only.** Desktop and phone steps are untested. Menus can vary.

Open ChatGPT. Look for **StudioLive 64 Plugin** under **Plugins → Installed**.

- **Found it?** Stay in the app and [check it in a new chat](#check-it-in-chatgpt).
- **First time?** [Add the ZIP once on the web](#web-setup). Reopen the app with the **same account and workspace**. If it still doesn’t appear, use the web version.

## Phone

Got this link by text? [Set up on a computer first](#web-setup). Then open the ChatGPT app with the same account and workspace and [check it in a new chat](#check-it-in-chatgpt). We haven’t tested the phone app.

## Web setup

**[Download the ChatGPT ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.11/StudioLive-64-Plugin-ChatGPT.zip)** and leave it zipped. Add it under **Plugins**, never as a chat attachment.

### 1. Open Plugins

Use your own account. Sign in at **[chatgpt.com/plugins](https://chatgpt.com/plugins)**. Choose **Add → Upload plugin archive**. Look at the top right. You may see **Add ZIP file**. Click any screenshot to enlarge it.

![ChatGPT Plugins page with Add at the top right and Upload plugin archive highlighted in the open menu](images/01-plugins.png)

No upload option? [Check your account’s access](https://help.openai.com/en/articles/20001497-troubleshooting-plugins-and-apps-in-chatgpt). Free and Go accounts can browse plugins. They can’t run the skill in this ZIP.

### 2. Add the ZIP

Select **click to upload** and choose `StudioLive-64-Plugin-ChatGPT.zip` from Downloads. If you see a folder instead, save the original ZIP again without unpacking it.

![In the New Plugin window, the arrow points to click to upload](images/02-choose.png)

Check the filename, then choose **Add plugin** at the bottom right.

![The selected ChatGPT ZIP appears above the Add plugin button](images/02-upload.png)

### 3. Connect

Look for **StudioLive 64 Plugin** with **1 skill**. Click **Connect**. Stop if you see an extra app or permission request. ChatGPT can still use its own tools, including web search.

![The plugin name, the Connect button at the top right and the Skills count of 1](images/03-connect.png)

### 4. Choose where to use it

**Desktop or phone** — Return to the app and [check it in a new chat](#check-it-in-chatgpt).

**Browser** — Select the last example, **Show the plugin version and welcome.** It opens a new chat.

![On the connected plugin page, select the last of the three examples to check the version](images/04-example.png)

## Check it in ChatGPT

In a new chat, type `@` and select **StudioLive 64 Plugin**. If you used the example above, it may already be selected. Send this only if you see the plugin name beside your message.

> Show the plugin version and welcome.

Look for **0.1.11**. Then select the plugin again for this question.

> For practice at home, can FlexMix 13 be a Matrix on a 64S?

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III Console Mixers manual, §5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

If the version is missing or wrong, or the answer disagrees, stop and [let us know](../CONTRIBUTING.md). When finished, open **Settings** on the plugin page to turn off the skill.

[OpenAI’s plugin instructions](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [What we tested](Testing.md) · [Choose an app](../README.md)
