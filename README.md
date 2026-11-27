# Planto Meet downloads

Files the Planto Meet desktop app downloads. Nothing private is kept here.

## Planto Meet app — latest: 1.2.2

Release [`v1.2.2`](https://github.com/PlantoOS/planto-meet-releases/releases/tag/v1.2.2)

| Computer | File | SHA-256 |
|---|---|---|
| Mac (Apple chip: M1–M4) | `Planto.Meet_1.2.2_aarch64.dmg` | `678a9ae5dc11e8c8b344fcd0a54d17f08bbe7bf870d91017b78cc036ea2e9f4b` |
| Windows 10/11 (64-bit) | `Planto.Meet_1.2.2_x64-setup.exe` | `3cb3800918ab42e9aa7988cf8ef17b9a7b04d538377e1cd34a3ad2051938a258` |

Installing:
- **Mac:** open the .dmg, drag Planto Meet to Applications. The first time, right-click the app → Open
  (the app is not yet signed with an Apple certificate). Allow Microphone, Screen & System Audio
  Recording and Accessibility when asked.
- **Windows:** run the setup file. If Windows SmartScreen warns, click "More info" → "Run anyway".
  Setup asks for administrator permission once, to add the Planto Meet Helper to Chrome.
- **Names from Google Meet:** the Planto Meet Helper (Chrome extension) adds names to transcripts.
  On Windows the installer adds it; on Mac the app offers it once. It goes live when the Chrome Web
  Store approves it. Without it, names still come from reading the Meet window.

## Speech model: Trelis Tara (Hindi and Hinglish)

Release [`models-1`](https://github.com/PlantoOS/planto-meet-releases/releases/tag/models-1) → `ggml-hinglish-tara-q5_0.bin`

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
