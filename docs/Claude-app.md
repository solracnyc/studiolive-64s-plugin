# Claude desktop app · StudioLive 64 Plugin

**64S only · Beta 0.1.11** · [Terminal](Other%20apps.md#claude-code) · [Claude on the web](#claude-on-the-web) · [Different app](../README.md)

Practice at home with made-up examples, away from the mixer. Never use chat for live sound, equipment changes or emergencies. Keep personal details and real settings out of chat. Decline any request for extra access.

## Desktop app

**[Download the Claude Code ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.11/StudioLive-64-Plugin-Claude-Code.zip)** and leave it zipped. Already added it? [Check it in Claude](#check-it-in-claude).

Use your own account. Claude saves uploads to it and may sync them to Claude Code.

**What we checked** — We imported this exact ZIP in Claude Desktop on Mac and tested Chat with Sonnet 5.6 at Medium. We reached the upload screen from Code, but have not tested a Code session or web upload. [Full test notes](Testing.md).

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

Use your own account. Open [Claude Plugins](https://claude.ai/plugins) in your browser. If you see **Customize**, choose **Plugins**. Use the [same Claude Code ZIP](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.1.11/StudioLive-64-Plugin-Claude-Code.zip) and follow [steps 2 and 3](#2-open-the-upload-screen). Keep it zipped. Account uploads can sync to Claude Code. We haven’t tested this ZIP on the web.

## Check it in Claude

After upload, **Plugins** should show **Studiolive 64**, one **ask** skill, **Only adds instructions for Claude**, and **v0.1.11**.

**Code tab** — Start a fresh local session in an empty folder. Type `/` and look for `studiolive-64:ask`. If it appears, send this.

```text
/studiolive-64:ask Show the plugin version and welcome.
```

**Chat or web** — Start a new chat. Type `/`, choose **ask** under **studiolive-64**, and send **Show the plugin version and welcome.**

If the skill is missing, check that **Studiolive 64** appears under **Plugins**, then [report the problem](../CONTRIBUTING.md). If you see **0.1.11**, select the same skill again and ask this.

> For practice at home, can FlexMix 13 be a Matrix on a 64S?

**No.** On the 64S, only FlexMixes **17–32** support Matrix mode. [PreSonus StudioLive Series III Console Mixers manual, §5.4, PDF page 38 (printed 34)](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=38).

If the version is missing or wrong, or the answer disagrees, stop and [let us know](../CONTRIBUTING.md). You can disable or remove the plugin under **Plugins** when finished.

[Claude’s desktop menus](https://code.claude.com/docs/en/plugins/install) · [How Claude plugins work](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Choose an app](../README.md)
