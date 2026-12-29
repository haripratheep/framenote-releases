# FrameNote — Windows Releases

**FrameNote** is a local-first Windows desktop app for reviewing and transcribing MP4/MOV recordings **100% offline**.

- **Zero cloud uploads:** recordings, audio, and transcripts never leave your computer.
- **No account or subscription:** everything needed runs locally inside one installer.
- **Instant video review:** click any timestamp or search exact phrases to jump straight to that moment.
- **Optional key terms:** add up to 20 names or special words per video before starting transcription.
- **Clean exports:** export timestamped `.txt` transcripts and extracted audio.

## Download
Grab the latest Windows installer from the [Releases](https://github.com/haripratheep/framenote-releases/releases) page.

## Beta Testing Notes
- **OS:** Windows 10 / 11 (64-bit)
- **Language:** English
- **Download / installed size:** ~732 MB installer / ~1.41 GB installed (speech model included for offline use)
- **Hardware tested so far:** NVIDIA RTX 3060 Laptop GPU (6 GB VRAM, 16 GB RAM). CPU-only mode works without an NVIDIA card — feedback from CPU-only, 8 GB RAM, and 4 GB GPU laptops is especially welcome.
- **Unsigned beta warning:** This beta installer is not code-signed yet, so Windows SmartScreen may show *"Windows protected your PC"*. Verify the SHA-256 hash on the release page first, then click **More info → Run anyway**.

## Feedback & Bug Reports
Please open an [Issue](https://github.com/haripratheep/framenote-releases/issues) in this repo with:
1. Your laptop CPU, GPU, and RAM
2. Approximate video length & how long transcription took
3. What worked well, or any error/crash you saw

## Privacy & Third-Party Licences
FrameNote sends no analytics, telemetry, or audio over the internet. Third-party licence texts and source notices (including GPL source offers for bundled open-source tools) are included inside the installed app under `resources/THIRD_PARTY_NOTICES.txt` and `resources/licenses/`.
