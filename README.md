# StudioLive 64 Plugin

**PreSonus StudioLive 64S** · [Español](docs/Espanol.md) · [Community beta 0.2.0](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.2.0)

**Meters moving but no sound?** Get help with mic setup, clearer vocals, monitor mixes and livestream audio. Learn to record rehearsals and save your mix. Answers in English or Spanish, with sources.

## Get started

**Tap the copy icon, then paste the message into your AI chat.**

```text
Help me install this
AI plugin. Ask which
app and device I use.
Follow the guide
one step at a time.

https://github.com/solracnyc/studiolive-64s-plugin
```

<details>
<summary><strong>Install it yourself or update</strong></summary>

Choose your app for the download and setup steps.

- **[ChatGPT](docs/ChatGPT.md#web-setup)** · Start on a computer, then use the [desktop app](docs/ChatGPT.md#desktop-app) or [phone](docs/ChatGPT.md#phone).
- **[Claude](docs/Claude-app.md)** · Desktop or [web](docs/Claude-app.md#claude-on-the-web).
- **[Codex](docs/Codex.md)** · Desktop or Terminal.
- **Claude Code** · [Desktop Code tab](docs/Claude-app.md#desktop-app) or [Terminal](docs/Other%20apps.md#claude-code).

[Other compatible apps](docs/Other%20apps.md#another-app-that-accepts-agent-skills) · [Setup help](CONTRIBUTING.md)

**Helping someone install?** Confirm their app and device. Use only the download and steps in the matching guide. Let them approve account changes. Help them select the plugin and check for **0.2.0**. Opening this page alone doesn't install it.

</details>

## Is this your mixer?

[![64S layout. The model name is to the right of the touchscreen. The channel faders are below. Open the PreSonus photo.](docs/images/64s-controls.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_frt_1_nr.png?v=1744353088&width=1445)

Look for **StudioLive 64S** to the right of the screen. Tap the front or rear panel drawing for the PreSonus photo.

**Stuck on a control?** If your chat accepts photos, select the plugin, attach a close-up and ask “What does this do?”

## Rear panel

[![64S rear layout. Two rows of inputs above one row of Mix outputs. Open the PreSonus photo.](docs/images/64s-rear.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_bck_1_nr.png?v=1768296677&width=1445)

On the [64S](https://www.presonus.com/products/studiolive-64s-digital-console-mixer), input **1** is at the top right. Two rows hold **32 mic/line inputs**. Below them are **16 Mix outputs**.

## Before your next rehearsal

Select the plugin and ask **“How do I set up a mic for rehearsal?”** Tap the diagram for a [step-by-step soundcheck](docs/Church.md#first-soundcheck).

[![One mic, three mixes. In this example the voice goes to the room through Main L/R, to the singer’s monitor through an Aux and to the livestream through USB. Open the soundcheck guide.](docs/images/64s-church.png)](docs/Church.md#first-soundcheck)

**I turned up the vocal in the room. Why is it still quiet in my in-ears?**

[Download the 26-second video](https://github.com/solracnyc/studiolive-64s-plugin/releases/download/v0.2.0/StudioLive-64S-Monitors-EN.mp4) · Silent MP4 with captions · Under 1 MB

[Read the monitor guide](docs/Monitors.md) · [Clearer vocals](docs/Church.md#clearer-vocals) · [Virtual soundcheck](docs/Church.md#virtual-soundcheck)

## Questions to try

Tell the plugin where you hear the problem. It can’t hear or control your mixer. [Why the Series III SE manual covers the 64S](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=5).

<details>
<summary><strong>Can two singers share one reverb but hear different amounts in their in-ears?</strong></summary>

Yes. Each singer needs a separate monitor mix. Each mix has its own **FX return** level, which determines how much of the shared reverb that singer hears.

[PreSonus StudioLive Series III SE Consoles — Owner’s Manual](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=39) · §5.5.1, item 5, PDF p. 39 (printed p. 35)

</details>

<details>
<summary><strong>First setup · Does the 64S have 64 places to plug in microphones?</strong></summary>

The 64S has **32 local mic/line inputs** and can mix **64 input channels** at once. Count what plugs into the console separately from what arrives over the network or USB.

[PreSonus owner’s manual, 64S rear panel, §3.1.5, PDF p. 16](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=16) · [PreSonus on input channel counts](https://support.presonus.com/hc/en-us/articles/360062440371-StudioLive-Series-III-Can-my-StudioLive-utilize-all-64-USB-AVB-channels)

</details>

<details>
<summary><strong>Clearer vocals · Why does the voice still sound muddy in my ears after I change the channel EQ?</strong></summary>

A monitor mix can receive the voice **before** the channel EQ shapes its tone. That’s how **Pre 1** works. **Pre 2** includes the channel EQ. The monitor mix also has its own processing and reverb level. A useful follow-up is “Does only one singer hear it, or does the room sound muddy too?”

[PreSonus owner’s manual, Aux sends and monitor mixes, §§5.2.1–5.2.2, PDF p. 33](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=33) · [FX returns, §5.5.1, PDF p. 39](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=39)

</details>

<details>
<summary><strong>In-ears · Can one guitar sit left in my ears and stay centered in the room?</strong></summary>

Yes, with a stereo monitor mix and both sides reaching your ears. One mono guitar input is enough. **Stereo Aux Pan** places it in that monitor mix independently of the room’s **Pan**. Panning moves that one sound left or right. It can’t recreate a stereo recording.

[PreSonus owner’s manual, Stereo Aux Pan, §6.7, item 3, PDF p. 53](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=53) · [Channel Pan, §6.3, PDF p. 47](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=47) · [PreSonus Universal Control manual, Stereo Link, §6.4.1, PDF p. 21](https://www.fmicassets.com/Damroot/Original/10112/UM_Universal-Control-for-StudioLive-Mixers_EN.pdf#page=21)

</details>

<details>
<summary><strong>Livestream · Why can the room hear the speaker but the stream can’t?</strong></summary>

The stream may use its own mix. Ask which mix receives the mic, which output carries that mix, and which input the streaming app hears. The mic socket, channel number and app input can all be different.

[PreSonus owner’s manual, audio routing, §12.3, PDF p. 112](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=112) · [USB sends, §12.3.4, PDF p. 115](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=115)

</details>

<details>
<summary><strong>Saving a setup · I see my Project on the computer. Is it on the mixer too?</strong></summary>

Universal Control shows a separate list for each storage location. **Internal** in the manual’s example is the local device. **Mixer** shows Projects and Scenes on the connected console. A familiar name on the computer alone can’t confirm a mixer copy. A **Project** holds routing and FlexMix modes. A **Scene** holds a mix within it.

[PreSonus Universal Control manual, storage locations, §11.1.1, PDF p. 36](https://www.fmicassets.com/Damroot/Original/10112/UM_Universal-Control-for-StudioLive-Mixers_EN.pdf#page=36) · [PreSonus owner’s manual, Projects and Scenes, §9.6, PDF p. 88](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=88)

</details>

<details>
<summary><strong>Recording · Does saving a Scene record the show? Can I record all 64 inputs to SD?</strong></summary>

A Scene saves mix settings. Recording the performance takes a separate recording session. The built-in SD recorder supports **up to 34 tracks**. The card’s speed can limit how many tracks it can reliably record.

[PreSonus owner’s manual, recording and Scenes, §§2.2.6–2.2.8, PDF p. 14](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=14) · [SD recording, §8.1, PDF p. 75](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=75)

</details>

## Keeping your guide current

The plugin, firmware and Universal Control update separately. [Check software and manuals](docs/Updates.md) · [Plugin releases](https://github.com/solracnyc/studiolive-64s-plugin/releases) · [Update your plugin](#get-started)

## Join the community beta

[Report a problem or suggest a question](https://github.com/solracnyc/studiolive-64s-plugin/issues/new?template=feedback.yml) in English or Spanish. Issues are public. [What to include](CONTRIBUTING.md)

**Models tested** · GPT-6.2 Sol, Claude Sonnet 5.6 and Claude Opus 5.6. [Results and limits](docs/Testing.md) · [Gemini is still in testing](docs/Testing.md#gemini-neon).

AI can make mistakes. Leave live changes to your sound team. [Security, privacy and AI reviews](SECURITY.md#security-reviews)

Churches, volunteers, schools and paid engineers may use this guide free and adapt it for internal training. Keep the license with team copies. For resale or public redistribution, see the [Community Use License](LICENSE). You can share the project link.

Independent community project. PreSonus and StudioLive are trademarks of PreSonus Audio Electronics, Inc. Product names identify compatible equipment and apps. No affiliation or endorsement is implied.
