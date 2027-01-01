# One mic, three mixes

**StudioLive 64S** · [Install the plugin](../README.md#get-started) · [Español](Iglesia.md) · [Clearer vocals](#clearer-vocals) · [Virtual soundcheck](#virtual-soundcheck)

**Where does the voice sound wrong?** Ask one person in the room, the singer wearing the monitor and someone listening to the stream. If two hear it clearly, start with the third path. Changing the mic gain can affect everyone.

[![One speech mic feeds a 64S channel. Three possible destinations are Main L/R to the room speakers, an Aux to the singer’s monitor system, and a separate mix patched to USB and the streaming app.](images/64s-church.png)](images/64s-church.png)

*This is one possible setup. Select the diagram to enlarge it.* Your stream might use a different connection or share the house mix.

[**See the full church diagram from PreSonus**](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=24) · [Find the 64S rear panel](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=16)

Use the first drawing to plan where the lectern, choir, band and monitors fit. It illustrates the Series III family. For actual 64S sockets, look for **3.1.5 StudioLive 64S** in the second link. Write down the real path for each mic. For example, *lectern → local input 3 → speech channel → Main L/R → room speakers*. Confirm each link on your own system.

## First soundcheck

Work before the event, off air. Have an experienced operator check your plan before changing the system. Start with the speakers, monitors, headphone levels and stream isolated. Keep people out of in-ears. If you don’t know where an output goes, trace and label it first. During a live service, follow your team’s established procedure. If sound is painful, move away immediately, remove headphones or in-ears, warn others and get onsite help.

1. **Protect what works.** Note input sources and current settings. In **Scenes**, check the current Project. Select an empty Scene slot on the right, press the **right Store** on the screen, name it and press **Enter**. To preserve Project settings like routing, use an empty Project slot on the left, the **left Store**, a new name and **Enter**. Stop if no slot is free. Check which Project contains your saved Scene. Verify your backup before changing sources. [Save Projects and Scenes](https://support.presonus.com/hc/en-us/articles/360055349512-StudioLive-Series-III-Consoles-Creating-Projects-and-Scenes) · [What a backup includes](https://support.presonus.com/hc/en-us/articles/360051881472-StudioLive-Series-III-Full-Backup-vs-Local-Saved-Projects-Scenes).
2. **Start with one known mic.** This example assumes an already connected local analog mic on a dedicated channel. Select the channel, confirm **Analog**, then choose **Input** in the Fat Channel. If it shows USB, SD or Network, find out why before continuing. Check the mic’s power requirements. Unneeded phantom power can harm some ribbon mics. [Phantom power, §3.2.1](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=19).
3. **Look at the input meter.** In a new setup start with low **Preamp Gain**. Have the speaker deliver a real line at performance volume. Adjust gradually for an average near the middle of the input meter, avoiding red peaks. If it clips, reduce gain. Check every mix that uses this mic after changing gain. Lowering a fader cannot repair distortion already at the input. [PreSonus level-setting walkthrough](https://support.presonus.com/hc/en-us/articles/115003513263-StudioLive-Series-III-Level-Setting-Procedure) · [Manual, §2.1](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=9).
4. **Follow one mix at a time.** Check the channel’s Main assignment for the room. For the singer, confirm the right Aux and the vocal send. For the stream, compare the chosen mix, its output patch and the app input. Once the path is confirmed, compare at a low listening level on one isolated destination. Keep the others isolated. Make one small change, repeat the same line and undo it if it doesn’t help. [Routing, §12.3](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=112).

**64S detail** · The same **Mix 1|17** button selects two mixes. Solid indicates the first layer and blinking the second. Check the selected mix before touching a fader. The master can follow that mix or be locked to Main. [FlexMixes, §5.1](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=31)

## Clearer vocals

| What you hear | What to compare at rehearsal |
| --- | --- |
| The pastor sounds muffled | Start with the mic. For a gooseneck at a lectern, Shure suggests aiming toward the mouth from about 8–16 inches (20–40 cm), slightly below and off center. Keep a lapel mic near the neckline and clear of fabric that rubs. [Shure’s worship audio guide](https://www.shure.com/en-US/docs/education/house-of-worship-audio-systems) |
| Words disappear when the band joins | Compare the same phrase alone and with the band. Try easing back one competing instrument in that mix before raising the voice. Return to the original balance if it makes no difference. [PreSonus on EQ](https://www.presonus.com/blogs/technical/how-do-i-use-an-eq) |
| The singer sounds nasal | During rehearsal, compare a small reduction near 1 kHz with the original at similar loudness. Undo it if the words lose clarity. [Voice chart, §13.4](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=124) |
| The voice sounds thin | Check mic distance first. The 200–400 Hz range contributes body. If you already cut there, compare with that cut undone before adding more EQ. [Voice chart](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=124) · [Vocal examples](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=125) |
| Some words jump out | Start with consistent mic distance. If the signal is clean, compare gentle compression on the loud phrases with the original. Listen for lost consonants or background noise surging between phrases. [Standard Compressor, §6.5.1](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=49) · [Starting examples, §13.3](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=122) |
| The monitor sounds washed out | Compare the direct voice with the reverb coming back to that Aux. One singer can hear less reverb while another keeps more. [Watch the 26-second monitor lesson](Monitors.md) · [FX returns, §5.5](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=39) |
| The floor monitor tends to squeal | Check mic direction, placement and what’s actually needed in that mix. Pre 2 includes compression that may increase feedback risk. Going to Pre 1 also bypasses channel EQ cuts that may be helping. Never deliberately provoke feedback to test it. [Aux positions, §5.2.1](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=33) · [RTA warning, §11.4](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=103) |
| Drums disappear online | People in the room hear the acoustic kit directly. The stream gets what reaches its feed. Compare an authorized rehearsal recording away from the room before changing the house mix. [Paul Clifford on streaming](https://www.churchproduction.com/education/improving-sound-for-your-live-stream/) |

**For the mix engineer** · When someone speaks over piano, the manual’s ducking example puts the compressor on the music and uses the speech mic as the key. Speech then reduces the music level. Start with manual balance before trying automation on a rehearsal copy. [Dialogue ducking, §13.8.2](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=133)

**Why is the mic missing from Key Source?** On the music input, look at the **Standard Compressor** screen. On the 64S, the manual lists channels 1–32 as possible triggers for inputs 1–32, and 33–64 for inputs 33–64. A speech mic on channel 3 is outside the listed group for a piano on channel 40. Try balancing them by hand before considering any routing changes. [Compressor screen](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=57) · [Key Source, item 15](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=58)

## Virtual soundcheck

Recorded tracks let you rehearse a balance without the musicians. They cannot tell you whether a live mic is positioned well or how close a wedge is to feedback. A saved Scene contains settings, not a performance.

**Before playback** · Stay off air. Isolate every output, keep listeners off in-ears, note live sources and verify the current Project, Scene and backup. Use an existing recording you have permission to play. If you cannot confirm the source or backup, stop before loading. Keep recording controls untouched.

### Recording on the console’s SD card

1. Use **Soundcheck** to choose the existing session. Check **Load Mix** *before* pressing **Recall**. Leave it off to avoid recalling the recorded mix. If enabled, it can change levels and other settings according to the recall filters.
2. **Recall** loads the session and engages the SD returns even with Load Mix off. The 64S recorder has 34 tracks. Treat unverified inputs as potentially live. Use **Play**, never Record. Compare through a controlled, low-level listening path.
3. **Stop** ends playback. It does not exit soundcheck. Press **Soundcheck again** to exit and disengage the SD returns. Track names remain. Check every expected input source, meter and mix before restoring outputs. Some channels may normally use AVB. Avoid changing all channels to Analog.

[Load Mix, §8.2](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=76) · [SD tracks, §8.3](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=77) · [Virtual Sound Check, §8.4](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=78) · [Scene filters](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=91) · [Default sources](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=138)

### Recording in Capture on a computer

In a new, empty Capture session, choose **Soundcheck Mode**, select the prior session and confirm. Skip the saved scene if offered to preserve the current mix. A synced mixer can switch all digital returns. Use **Play** and leave **Record** alone. When finished, stop and select the same mode button again to exit. Verify sources and meters before restoring any output. [PreSonus Capture walkthrough](https://support.presonus.com/hc/en-us/articles/6975553838605-Capture-Virtual-Soundcheck)

## Learn by listening

- [MxU’s church mix on a 64S](https://www.youtube.com/watch?v=QCcVAAuEWrY&t=829s) · Listen to vocals at 13:49, then the full band at 20:44. Which syllables remain clear? No show file is needed.
- [Richard Gaspard’s PreSonus lessons](https://support.presonus.com/hc/en-us/articles/31349701882509-StudioLive-Series-III-Features-Snapshots-Playlist) · Explore monitor mixes, Scene Safe and Capture. Some videos show a different Series III console.
- [John Spicer’s 64S experience](https://www.churchproduction.com/gear/presonus-studiolive-64s-digital-mixer/) · A church engineer’s perspective on the console and virtual soundcheck.
- [PreSonus on gain staging](https://www.presonus.com/blogs/technical/getting-started-with-gain-staging) · Learn why preamp level and mix balance are separate decisions.
- [Mic placement for piano](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=119) · [Guitar amps](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=120) · [Drum overheads](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=121) · Examples from the console manual.

All numbered sections refer to the **PreSonus StudioLive Series III SE Consoles Owner’s Manual**, edition 70-22000443-B. [Section 1.2 lists the 64S](https://www.fmicassets.com/Damroot/Original/10153/OM_StudioLive-Series-III-Console-Mixers_EN.pdf#page=5). PDF page numbers are four higher than the printed numbers in this edition. Engineer examples illustrate choices. Check the model before relying on control names.

[Install or update](../README.md#get-started) · [Tell us where you got stuck](../CONTRIBUTING.md)
