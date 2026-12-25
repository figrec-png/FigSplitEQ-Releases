# FigOnset EQ 1.4.2

**FigSplitEQ is now FigOnset EQ.** Your license, trial time and presets carry over. The sound is unchanged.

FigOnset EQ lets you EQ the attack and sustain of a sound separately. Bring out a snare hit while softening the ring, or add definition to a bass line without thinning the low end.

## Rust in the Machine

The **125 factory presets** include five track settings from the song, with Init available separately. Open **Factory → Rust in the Machine** in the plug-in and choose a track.

- **Pulse Kick** adds punch around 89 Hz. **Bass** clears space for it in the low mids.
- **Rust Piston** shapes the low synth pulse. **Wire Rhythm** uses dynamic EQ at 110 Hz and 4.4 kHz.
- **Main Output** lifts the low and high shelves and softens the sustained mids.

**EQ only** and the preset arrows recall these five curves at 0 dB output. **Match song levels** recalls the original output trims. Check your meters before selecting Pulse Kick (+9.75 dB) or Wire Rhythm (+4.86 dB). All 120 previous presets remain available.

The same installer includes a **14-day trial** and Moonbase activation. The trial starts when the plug-in first loads, which may happen during a DAW scan. No sign-in is required for the trial. After it expires, audio passes through unprocessed until you activate a license.

[**Get the installers**](https://github.com/figrec-png/FigOnsetEQ-Releases/releases)

| Platform | Format | Installation |
| --- | --- | --- |
| macOS 12 or later on Apple silicon or Intel | Audio Unit and VST3 | Open the signed, Apple-notarized `.pkg` and select either format or both. |
| Windows x64 | VST3 | Run the `.exe` installer. **This Windows installer is unsigned.** Windows may display a SmartScreen warning. |

Close your DAW before installing. If you already use FigSplitEQ, install over your existing copy and select the same formats. Leave your old preset folders and plug-in files in place. Reopen it and look for **FigOnset EQ** under **Fig Audio**. Rescan your plug-ins if needed.

To unlock the plug-in, click the trial indicator or choose **Activate license** in the gear menu and sign in with the account you used to buy it.

[Hear FigOnset EQ and see current pricing](https://figproaudio.com/figonseteq.html) · [First session guide](https://figproaudio.com/guides/getting-started-with-figonseteq/)

## What we tested

We loaded a 1.4.1 session state and user preset in 1.4.2 and checked all 234 parameter IDs and values. They matched. Both Mac plug-in formats passed pluginval level 10, and the Audio Unit passed strict AU validation. On Windows x64, we checked installation, VST3 validation at level 10 without the GUI, and uninstall.

[Release notes and SHA-256 checksums](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.2)

The ZIP and TAR archives that GitHub generates contain this download guide only. Use the installer for your platform.

[Fig Pro Audio](https://figproaudio.com/) · [Support](https://figproaudio.com/support.html)
