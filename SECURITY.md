# Safety and privacy

StudioLive 64 Plugin is an independent community reference for the PreSonus StudioLive 64S. It explains documented features and offers preparation and rehearsal steps with source links. It has no connection to your console and cannot verify your settings. AI can misread a question or cite the wrong page.

## Security reviews

**Does it need access to my mixer or microphone?** No. The three 0.2.0 ZIPs contain written guidance, settings and license text. The plugin needs no passwords, network discovery or extra permissions. Decline any request for extra access. The optional videos are separate downloads.

We used these AI tools for defensive security reviews.

- **[0.2.0](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.2.0) · January 1, 2027** — Anthropic’s **Claude Mythos 5.2** examined the unpacked contents of all three packages and four setup guides. It found no executable scripts, connectors or requests for extra permissions. **Claude Opus 5.6** also reviewed the release candidate and its installation instructions.
- **[0.1.11](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.1.11) · December 29, 2026** — We ran OpenAI’s **Codex Security** with **Daybreak mode enabled in GPT-6 Sol**. The scan covered the three ZIPs, guides, screenshots and repository history. It reported no findings for that build.

These checks cover the files above. They cannot certify an app, guarantee an AI answer or verify a live setup. See [what we tested in each app](docs/Testing.md).

## Using the guide

- The Terminal instructions use commands in an installed app. Some apps may activate the skill automatically, including apps that import the [portable skill](docs/Other%20apps.md#another-app-that-accepts-agent-skills). Check your app’s settings.
- For a quiet rehearsal, protect the stored mix and recordings first. Before any source change, isolate the room, monitors, headphones and stream. Verify each input before restoring outputs. Avoid deliberately creating feedback. For a live event, leave the equipment alone and contact the trained sound lead. In danger, get clear and seek local emergency help. Do not wait for an AI response.
- A mixer photo or screenshot is welcome in a chat that supports images. Crop out private details such as passwords, Wi-Fi settings, contact details or faces in the background. Keep recordings, logs and configuration files private. Your AI provider processes your messages under your account settings. The app can use tools or search the web despite instructions to rely on the notes. Opening a manual or support link contacts its publisher.
- Open only a download linked by this project. The [file checksums](downloads/SHA256SUMS) identify the current build. Manual PDFs use `www.fmicassets.com`. Support articles use `support.presonus.com`. The [PreSonus download selector](https://www.presonus.com/pages/support-documents-downloads?product=studiolive-64s-digital-console-mixer) also lists the documentation. [PreSonus explains why Universal Control now carries the Fender name](https://support.presonus.com/hc/en-us/articles/42636356381709-PreSonus-Universal-Control-is-now-called-Fender-Universal-Control-v5-for-Mac-and-PC). Fender may ask you to sign in at `my.fender.com` for release notes. You can use this guide without a Fender account.

Training examples may link to PreSonus, Shure, YouTube and Church Production. Use the source for the model shown. The community guide does not require third-party show files or presets.

## Report a concern

For a wrong answer, unsafe suggestion or setup problem, describe the problem without identifying details through [Beta feedback](CONTRIBUTING.md). Public issues are visible to everyone. For security or privacy concerns, use GitHub’s private **Report a vulnerability** option under **Security** if available. Otherwise request a private contact from the maintainer without posting any details. Stop using the affected copy.

## Updates and withdrawal

Each imported ZIP is a separate copy. Check this repository for corrections and the current version before repeating a test. If a build is withdrawn, disable or remove your copy. The maintainer cannot remove it from your account. Removing the plugin does not necessarily remove old chats.
