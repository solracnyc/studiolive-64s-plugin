# Claude · StudioLive 64 Plugin

**PreSonus StudioLive 64S · Community beta 0.1.14** · [Terminal](Other%20apps.md#claude-code) · [Claude on the web](#claude-on-the-web) · [Different app](../README.md)

The same ZIP works for Claude Desktop on Mac and for [Claude Code in Terminal](Other%20apps.md#claude-code). In the desktop app, leave the ZIP closed. In Terminal, unzip it first. [Guía en español](Espanol.md)

## Desktop app

**[Download the Claude ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.14/StudioLive-64-Plugin-Claude-Code.zip)** and leave it zipped. If you already have an older copy, follow the update steps below.

Use your own account. Claude saves uploads to it and may sync them to Claude Code. When updating, check the version under **Plugins** before starting a new chat.

**Already using Studiolive 64?** Open [Your plugins](https://claude.ai/plugins/yours) on the web. Next to **Studiolive 64**, choose **… → Upload new version → Choose a file**. Select the new ZIP, click **Upload** and [check the version](#check-it-in-claude).

We tested 0.1.14 in Claude Code in Terminal. We haven’t tested this version in the web or desktop apps. We checked the web update with 0.1.12 and Mac desktop Chat with 0.1.11. [Full test notes](Testing.md).

### 1. Find Plugins

- **Code tab** — Start in an empty folder you created. If Claude asks about folder trust, check the path and stop if unsure. In a local session, click **+** next to the message box. Select **Plugins → Manage plugins**. Some versions show **Add plugins** or **Browse plugins**.
- **Chat tab** — Open **Explore** in the sidebar, then choose **Plugins** at the top. If your sidebar shows **Customize**, choose **Customize → Plugins**.

### 2. Open the upload screen

To the right of the search bar, choose **Add → Upload plugin**. Click either screenshot to enlarge it.

![Claude desktop with Plugins at the top and Add and Upload plugin highlighted at the right of the search bar](images/claude-plugins.png)

### 3. Choose the ZIP

Click **browse** in the large box. Choose `StudioLive-64-Plugin-Claude-Code.zip` from Downloads. If you see a folder, download the original ZIP again without opening it. Check the name, then click **Upload** at the lower left.

![The Claude upload screen with the file picker in the middle and the Upload button at bottom left highlighted](images/claude-upload.png)

If the upload is missing, rejected or asks for extra access, stop and [let us know](../CONTRIBUTING.md). You can also use [Terminal](Other%20apps.md#claude-code). Otherwise [check it in Claude](#check-it-in-claude).

## Claude on the web

Use your own account. Open [Claude Plugins](https://claude.ai/plugins) in your browser. If you see **Customize**, choose **Plugins**. Use the [same Claude Code ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.14/StudioLive-64-Plugin-Claude-Code.zip) and follow [steps 2 and 3](#2-open-the-upload-screen). Keep it zipped. For an existing copy, use the **Upload new version** steps [above](#desktop-app).

## Check it in Claude

After upload, **Plugins** should show **Studiolive 64**, one **ask** skill, **Only adds instructions for Claude**, and **v0.1.14**.

**Code tab** — Start a fresh local session in an empty folder. Type `/` and look for `studiolive-64:ask`. If it appears, send this.

```text
/studiolive-64:ask Show the plugin version and welcome.
```

**Chat or web** — Choose **Try in chat** on the plugin page. Keep **ask** selected and replace any sample text with **Show the plugin version and welcome.** In a new chat you can also type `/` and select **ask** under **studiolive-64**.

If the skill is missing, check that **Studiolive 64** appears under **Plugins**, then [report the problem](../CONTRIBUTING.md). If you see **0.1.14**, select the same skill again and ask this.

> Can FlexMix 13 be a Matrix on the 64S?

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III SE Consoles — Owner’s Manual, section 5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

If you see an older version, use [Upload new version](#desktop-app), then check again in a fresh chat. If the version is still missing or wrong, or the answer disagrees, [let us know](../CONTRIBUTING.md). You can disable or remove the plugin under **Plugins** when finished.

If attachments are available, try a photo of your mixer screen with “What do these controls mean?” Leave live changes to your sound team. You can ask for a quiz or the GitHub feedback link at any time.

[Claude’s desktop menus](https://code.claude.com/docs/en/plugins/install) · [How Claude plugins work](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Choose an app](../README.md)
