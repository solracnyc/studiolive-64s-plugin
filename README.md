# StudioLive 64 Plugin

**PreSonus StudioLive 64S** · [Español](docs/Espanol.md) · [Community beta 0.2.0](https://github.com/solracnyc/studiolive-64s-plugin/releases/tag/v0.2.0)

Get help setting up a microphone, hearing a singer clearly or rehearsing without the band. Ask in English or Spanish and get a short answer with a link to the source.

## Get started

**Install the plugin in your app first.** Choose your app below. The guide for your app includes the correct download and update steps.

- **[ChatGPT](docs/ChatGPT.md#web-setup)** · [Web setup with pictures](docs/ChatGPT.md#web-setup) · [Desktop](docs/ChatGPT.md#desktop-app) · [Phone](docs/ChatGPT.md#phone)
- **[Claude](docs/Claude-app.md)** · [Desktop](docs/Claude-app.md#desktop-app) · [Web](docs/Claude-app.md#claude-on-the-web)
- **[Codex](docs/Codex.md)** · [Desktop](docs/Codex.md#desktop) · [Terminal](docs/Codex.md#terminal)
- **[Claude Code](docs/Other%20apps.md#claude-code)** · [Desktop Code tab](docs/Claude-app.md#desktop-app) · [Terminal](docs/Other%20apps.md#claude-code)

In a new chat, **select StudioLive 64 Plugin** (in Claude, choose **Studiolive 64 → ask**). Try asking **“How do I get one microphone ready for rehearsal?”** Select the plugin whenever you ask a new question. Check for **0.2.0** in your app or follow the version check in your setup guide. Opening this page alone doesn't install it.

[Other compatible apps](docs/Other%20apps.md#another-app-that-accepts-agent-skills) · [Setup help](CONTRIBUTING.md) · [Test results](docs/Testing.md)

## Before your next rehearsal

**[One mic, three mixes](docs/Church.md)** · Follow the voice to the room, the singer and the livestream. Includes a diagram, a first soundcheck and a way to rehearse with recorded tracks.

[Clearer vocals](docs/Church.md#clearer-vocals) · [Virtual soundcheck](docs/Church.md#virtual-soundcheck) · [Monitor lesson](docs/Monitors.md) · [Questions to try](#questions-to-try)

## Is this your mixer?

[![64S layout. The model name is to the right of the touchscreen. The channel faders are below. Open the PreSonus photo.](docs/images/64s-controls.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_frt_1_nr.png?v=1744353088&width=1445)

Look for **StudioLive 64S** to the right of the screen. Select either mixer drawing to open a real photo from PreSonus. [Control surface](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_frt_1_nr.png?v=1744353088&width=1445) · [Rear panel](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_bck_1_nr.png?v=1768296677&width=1445).

**Have a photo?** If your chat accepts images, select the plugin, attach a photo of the mixer or a screenshot and ask **“What does this mean?”** A close-up of the label helps. If the guide doesn’t cover that control, it should say so.

## Rear panel

[![64S rear layout. Two rows of inputs above one row of Mix outputs. Open the PreSonus photo.](docs/images/64s-rear.png)](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_bck_1_nr.png?v=1768296677&width=1445)

[Open the full-size PreSonus photo](https://www.presonus.com/cdn/shop/files/2779200404_pre_aud_bck_1_nr.png?v=1768296677&width=1445). The drawing simplifies the panel. The model name is on the left. On the right, the top two rows hold **32 mic/line inputs**. The row below holds **16 Mix outputs**. Input **1** is at the top right. [See the 64S product page](https://www.presonus.com/products/studiolive-64s-digital-console-mixer).

Try asking **“If I see 32 input sockets, how can this mixer handle 64 channels?”**

## Questions to try

> **Can two singers share one reverb but hear different amounts in their in-ears?**
>
> Yes. Each singer needs a separate monitor mix. Each mix has its own **FX return** level, which determines how much of the shared reverb that singer hears.
>
> [PreSonus StudioLive Series III SE Consoles — Owner’s Manual](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=39) · §5.5.1, item 5, PDF p. 39 (printed p. 35)

Open a question for a short answer, or ask it in your app. Mention **where you hear the problem** — in the room, in one singer’s ears or on the stream. The plugin can’t hear or control your console. [Why the Series III SE manual includes the 64S](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=5).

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

The plugin, mixer firmware and Universal Control have separate versions. This guide uses a snapshot of the manuals and release notes. For example, a [64S Mono fader issue listed in the 4.7 notes](https://www.fmicassets.com/Damroot/Original/10111/UC_4_7_Release_Notes.pdf#page=3) appears in the [5.0.1 fixes](https://www.fmicassets.com/Damroot/Original/10149/Fender_Universal_Control_5_0_1_Release_Notes_v2.pdf#page=3). Knowing the firmware helps you decide which advice applies.

[Check the 64S software list and manuals](docs/Updates.md) · [Get the newest plugin beta](https://github.com/solracnyc/studiolive-64s-plugin/releases) · [How to add it to your app](#get-started)

## Join the community beta

What did you hear, what did you expect, and which app did you use? A short example helps us improve the next version.

**[Open a GitHub issue](https://github.com/solracnyc/studiolive-64s-plugin/issues/new?template=feedback.yml)** to suggest a question, report a problem or flag a page that doesn’t match the answer. English and Spanish are welcome. [What to include](CONTRIBUTING.md) · Issues are public.

**Models tested** · GPT-6.2 Sol, Claude Sonnet 5.6 and Claude Opus 5.6. [Results, effort levels and test limits](docs/Testing.md) · [Gemini Neon is still in testing](docs/Testing.md#gemini-neon).

AI can make mistakes. For live changes, work with your sound team.

[Safety and privacy](SECURITY.md) · [Community Use License](LICENSE)

Churches, volunteers, schools and paid engineers may use this guide free and adapt it for internal training. Keep the license with team copies. For resale or public redistribution, see the [license](LICENSE). You can share the project link.

Independent community project. PreSonus and StudioLive are trademarks of PreSonus Audio Electronics, Inc. Product names identify compatible equipment and apps. No affiliation or endorsement is implied.
