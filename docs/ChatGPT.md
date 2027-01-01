# ChatGPT · StudioLive 64 Plugin

**PreSonus StudioLive 64S · Community beta 0.1.14** · [Web setup](#web-setup) · [Phone](#phone) · [Different app](../README.md)

Start on a computer with the [illustrated web setup](#web-setup). Add the StudioLive 64S guide and ask a mixer question in your own words. The guide should give a short answer and link to the PreSonus source automatically. [Guía en español](Espanol.md) · [Using Codex?](Codex.md)

## Desktop app

We verified the web setup with an earlier beta. We haven’t tested 0.1.14 in ChatGPT on the web, desktop or phone.

Open ChatGPT. Look for **StudioLive 64 Plugin** under **Plugins → Installed**.

- **Found it?** Stay in the app and [check it in a new chat](#check-it-in-chatgpt).
- **First time?** [Add the ZIP once on the web](#web-setup). Reopen the app with the **same account and workspace**. If it still doesn’t appear, use the web version.

## Phone

Got this link by text? [Set up on a computer first](#web-setup). Then open the ChatGPT app with the same account and workspace and [check it in a new chat](#check-it-in-chatgpt). We haven’t tested the phone app.

## Web setup

Screenshots show an earlier beta. Use the ZIP linked on this page and verify the version in a new chat.

**Before you download** — The plugin needs a ChatGPT account with access to plugin extensions. Free and Go accounts can browse plugins but can’t run this skill. [Check your account’s access](https://help.openai.com/en/articles/20001497-troubleshooting-plugins-and-apps-in-chatgpt).

**[Download the ChatGPT ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.14/StudioLive-64-Plugin-ChatGPT.zip)** and leave it zipped. Add it under **Plugins**, never as a chat attachment.

**Already have StudioLive 64 Plugin?** Open it in [Plugins](https://chatgpt.com/plugins). Choose **… → Edit**, then **… → Upload new version → Choose file**. Select the new ZIP. When you see **New version uploaded**, open the plugin and [check it in ChatGPT](#check-it-in-chatgpt).

### 1. Open Plugins

Use your own account. Sign in at **[chatgpt.com/plugins](https://chatgpt.com/plugins)**. Choose **Add → Upload plugin archive**. Look at the top right. You may see **Add ZIP file**. Click any screenshot to enlarge it.

![ChatGPT Plugins page with Add at the top right and Upload plugin archive highlighted in the open menu](images/01-plugins.png)

### 2. Add the ZIP

Select **click to upload** and choose `StudioLive-64-Plugin-ChatGPT.zip` from Downloads. If you see a folder instead, save the original ZIP again without unpacking it.

![In the New Plugin window, the arrow points to click to upload](images/02-choose.png)

Check the filename, then choose **Add plugin** at the bottom right.

![The selected ChatGPT ZIP appears above the Add plugin button](images/02-upload.png)

### 3. Connect

Check the name **StudioLive 64 Plugin**. Look for **Skills 1** below the examples, then click **Connect** at the top right. Stop if you see an extra app or permission request. ChatGPT can still use its own tools, including web search.

![The StudioLive 64 Plugin header with an arrow pointing to Connect at the top right](images/03-connect.png)

### 4. Choose where to use it

**Desktop or phone** — Return to the app and [check it in a new chat](#check-it-in-chatgpt).

**Browser** — Select the last example, starting with **Show the plugin version and welcome.** It opens a new chat with the plugin selected.

![On the connected plugin page, select the last of the three examples to check the version](images/04-example.png)

## Check it in ChatGPT

In a new chat, type `@` and select **StudioLive 64 Plugin**. If you used the example above, it may already be selected. Send this only if you see the plugin name beside your message.

> Show the plugin version and welcome. Read the selected plugin’s current skill file first. Ignore earlier chats.

Look for **0.1.14**. Then select the plugin again for this question.

> Can FlexMix 13 be a Matrix on the 64S?

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III SE Consoles — Owner’s Manual, section 5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

**Seeing a different version?** The plugin page shows the installed version under **Information → Version**. If it says 0.1.14 but the chat gives an older answer, open a new chat and use the full message above. If it still disagrees, [let us know](../CONTRIBUTING.md). You can turn the skill off under **Settings** on the plugin page.

Select the plugin when you have another question. You can also ask for a quiz or the GitHub feedback link. If attachments are available, try a photo of your mixer screen with “What do these controls mean?” Leave live changes to your sound team.

[OpenAI’s plugin instructions](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [What we tested](Testing.md) · [Choose an app](../README.md)
