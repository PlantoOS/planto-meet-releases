# Planto Meet downloads

Files the Planto Meet desktop app downloads. Nothing private is kept here.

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
