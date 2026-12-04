# Planto Meet downloads

Files the Planto Meet desktop app downloads. Nothing private is kept here.

## Planto Meet app — latest: 1.2.3

Release [`v1.2.3`](https://github.com/Planto-AI/planto-meet-releases/releases/tag/v1.2.3)

| Computer | File | SHA-256 |
|---|---|---|
| Mac (Apple chip: M1–M4) | `Planto.Meet_1.2.3_aarch64.dmg` | `1d19e982a77d533f2e73ce6fae8387f1a6e79c9c572388b95dc87843139ae32c` |
| Windows 10/11 (64-bit) | `Planto.Meet_1.2.3_x64-setup.exe` | `75f65a48098d00ea4603b74477b29912aeed14f148d2219f4fad46126316de5e` |

Installing:
- **Mac:** open the .dmg, drag Planto Meet to Applications. The first time, right-click the app → Open
  (the app is not yet signed with an Apple certificate). Allow Microphone, Screen & System Audio
  Recording and Accessibility when asked.
- **Windows:** run the setup file. If Windows SmartScreen warns, click "More info" → "Run anyway".
  Setup asks for administrator permission once, to add the Planto Meet Helper to Chrome.
- **Updates:** from 1.2.3 the app updates itself when no call is running. On 1.2.2, click the Planto Meet
  icon near the clock and choose the update check, or install this file over the old one.
- **Names from Google Meet:** the Planto Meet Helper (Chrome extension) adds names to transcripts.
  On Windows the installer adds it; on Mac the app offers it once. It is live on the Chrome Web Store. Without it, names still come from reading the Meet window.

## Speech model: Trelis Tara (Hindi and Hinglish)

Release [`models-1`](https://github.com/Planto-AI/planto-meet-releases/releases/tag/models-1) → `ggml-hinglish-tara-q5_0.bin`

| | |
|---|---|
| Source | [Trelis/tara](https://huggingface.co/Trelis/tara), revision `4dd4782d65ed8c9690b52478e4419d577fff40be` |
| Made by | Trelis Research, licensed Apache-2.0 ([LICENSE-Tara-Apache-2.0.txt](LICENSE-Tara-Apache-2.0.txt)) |
| Changes | Converted to whisper.cpp (ggml) format with the full vocabulary kept, so the `<|mixedcode|>` token can be found by name; quantized to q5_0. Weights otherwise unchanged. |
| Size | 1,081,193,824 bytes |
| SHA-256 | `4e87d81acc938982c72de5398af1f59867c9ff005ad80455fb8755cc48d1b76e` |

The app checks the SHA-256 after downloading. Tara's code-mixed mode needs a small whisper.cpp
change (inserting `<|mixedcode|>` after `<|hi|>`); without it the file still loads but Tara
does not use that mode.
