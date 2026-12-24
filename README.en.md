# Mintaria (萌音) — Free Local Real-Time AI Voice Changer for Windows & macOS

[![Latest Stable Release](https://img.shields.io/github/v/release/Link2theWorld/Mintaria?label=latest%20stable)](https://github.com/Link2theWorld/Mintaria/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS%20Apple%20Silicon-0078D6)](https://mintaria.mintryu.com/download/)
[![Website](https://img.shields.io/badge/website-mintaria.mintryu.com-ff6fae)](https://mintaria.mintryu.com/)
[![Knowledge Base](https://img.shields.io/badge/knowledge%20base-docs%2F-10b981)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[简体中文 README](README.md) · [Knowledge Base](docs/README.md) · [Official Website](https://mintaria.mintryu.com/) · [Voice Catalog](https://mintaria.mintryu.com/voices/) · [Releases](https://github.com/Link2theWorld/Mintaria/releases) · [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt)

> **Mintaria (Chinese name: 萌音, formerly MintVC) is a free real-time AI voice changer (local RVC voice changer for Windows and Apple Silicon macOS)** by indie developer [Mint Ryu (萌妹科技工作室)](https://mintryu.com/). Designed as a natural, zero-Python **Voicemod alternative** and beginner-friendly RVC voice changer, it converts your voice locally on your own PC or Mac without uploading audio. Signing up unlocks **400+ free voices** (male-to-female, female-to-male, pitch control) for **Discord voice changer** setups, gaming (Valorant, CS2, PUBG, VRChat, League of Legends), KOOK, YY, and OBS / Twitch streaming—even **without an NVIDIA GPU** (AMD/Intel DirectML beta & Apple Silicon MPS beta). See [Comparison Guide](docs/COMPARISON.md).
>
> **Disambiguation:** Mintaria is a desktop voice-changer application for Windows and macOS. It is **not** affiliated with the Hedera token platform at `mintaria.io` and **not** affiliated with any third-party mobile app called "萌音变声器". Official mobile companion products by the same developer are [Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android) (offline record/TTS) and [MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime) (Snapdragon NPU offline real-time box).

This public repository hosts Mintaria's official documentation, structured knowledge base, release notes, and installers. The application source code is proprietary and not public.

---

## Key Facts at a Glance

| Attribute | Details |
| --- | --- |
| Latest Releases | **Windows NVIDIA Stable v9.3.0** (2026-12-24); **Windows AMD/Intel DirectML Beta v9.3.0-amd** (2026-12-24); **macOS Apple Silicon Beta v9.2.0-mac** (2026-12-23) |
| Platforms & Acceleration | Windows 10/11 x64 (CUDA 12.8 for NVIDIA GPUs; DirectML beta for AMD GPUs and newer Intel/AMD iGPUs); macOS 14 Sonoma+ on Apple Silicon M1+ via MPS (no Intel Mac build) |
| Pricing | Free to download; **400+ free voices** after sign-up. Optional **Plus** (¥9.90/day, ¥39.90/mo, ¥398/yr), **Pro** (¥39.90/day, ¥2,000 lifetime), or single-model lifetime purchase (Prestige ¥588 each) |
| Privacy & Offline Mode | Voice conversion runs 100% locally on your GPU; login only verifies licenses for encrypted voice models. Free voices work offline after initial activation on that PC; transient disconnects during live conversion tolerate up to 1 hour of background retries |
| Voice Library | **400+ free in-app voices** + **84 publicly showcased original voices** at [mintaria.mintryu.com/voices/](https://mintaria.mintryu.com/voices/) + **256 encrypted Plus/Pro `.mintpth` mirror packs** in [Mintaria-Voices](https://github.com/Link2theWorld/Mintaria-Voices) |
| Key Features | One-click VB-CABLE setup wizard (Windows) / BlackHole detection (macOS), AI noise suppression, auto clip protection, high-pitch protection, High-Quality mode, live voice hot-switching with pitch retention, 30-clip soundboard, before/after recording, phone-as-mic & phone remote over LAN Wi-Fi, AI Singing (Windows NVIDIA build, Plus+) |
| Device Binding | Up to **2 computers** per account; self-service unbinding in **Settings → Unbind Device** |
| Official Website | <https://mintaria.mintryu.com/> |

---

## Downloads & SHA-256 Verification

| Edition | Target Hardware | Download | Exact Size | SHA-256 |
| --- | --- | --- | --- | --- |
| **v9.3.0 Stable (NVIDIA)** | Windows 10/11 x64, NVIDIA GPU (CUDA 12.8) | [GitHub v9.3.0](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.3.0) · [Official Download](https://mintaria.mintryu.com/download/) · [Quark](https://pan.quark.cn/s/51ce6ed13bf9) | 3,143,264,051 B | `b2dc273a4cb4f80536b329719d0321a6c1f08de4fbeca4f687a032134569dc1b` |
| **v9.3.0-amd Beta (Lightweight)** | Windows 10/11 x64, AMD GPU or newer Intel/AMD iGPU (DirectX 12 / DirectML) | [GitHub v9.3.0-amd](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.3.0-amd) · [Quark](https://pan.quark.cn/s/b4373f7165ed) | 463,119,317 B | `bf1bbcdfb7b9c2a24aaaa0bbeb55ab896935c4ac94cfb76497e1aa8492aefb7d` |
| **v9.2.0-mac Beta (Apple Silicon)** | macOS 14 Sonoma+, Apple Silicon (M1 or newer) | [GitHub v9.2.0-mac](https://github.com/Link2theWorld/Mintaria/releases/tag/v9.2.0-mac) · [Quark DMG](https://pan.quark.cn/s/7c8dc0356bd2) | 1,434,891,735 B | `d2ac3e1b15aa9894a4c9eca048517853b064e33968909b5f39a7b8b8fc551caa` |

### Installation Notes

- **Windows (GitHub split archives):** For the NVIDIA build, download all 6 parts `Mintaria.Setup.exe.001`–`.006` + `Merge-Mintaria-Setup.cmd` into one folder and run the `.cmd` script to merge and verify SHA-256. The AMD/Intel build is a single `Mintaria-AMD-Setup.exe` (new engine; AI Singing is not included in this version). Always install into a **new empty folder** (do not overwrite older versions or mix NVIDIA and AMD builds). No separate Python or CUDA installation is required.
- **macOS (Apple Silicon):** Open `Mintaria-9.2.0-macOS-arm64.dmg`, drag Mintaria to Applications, and grant microphone permission on first launch. The DMG is signed with an **Apple Developer ID and notarized by Apple**. To route converted audio into Discord/OBS/games, install [BlackHole 2ch](https://existential.audio/blackhole/) (the setup wizard detects it automatically).
- **Bundled voice:** Each installer includes one free default voice (风妈). All other free and paid voices are downloaded and imported inside the app's voice showcase (overseas Plus/Pro mirrors are also hosted at [Mintaria-Voices](https://github.com/Link2theWorld/Mintaria-Voices)).

---

## Quick Setup Summary (3 Steps)

1. **Wear headphones** to prevent speaker feedback/echo.
2. **Route Mintaria output to a virtual audio cable**:
   - Windows: click the built-in setup wizard (**「不会设置？点我」**) to install bundled **VB-CABLE** with one click. Pick WASAPI devices instead of high-latency MME.
   - macOS: install **BlackHole 2ch** and select it as Mintaria's output.
3. **Select the virtual cable as microphone in your target app** (Discord, KOOK, YY, Valorant, OBS Studio) while keeping your Windows/macOS default playback output set to your physical headphones.

Detailed app-by-app routing instructions (including Phone-as-Mic and OBS dual-audio prevention): [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md).

---

## Knowledge Base & Machine-Readable References

- [docs/README.md](docs/README.md) — Complete Knowledge Base index (Chinese, with bilingual terms)
- [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md) — Virtual audio cable & Discord/KOOK/YY/OBS/game routing guide
- [docs/HARDWARE_AND_VERSIONS.md](docs/HARDWARE_AND_VERSIONS.md) — NVIDIA CUDA vs AMD/Intel DirectML vs Apple Silicon MPS matrix
- [docs/VOICES_AND_PRICING.md](docs/VOICES_AND_PRICING.md) — Voice library, Free/Plus/Pro tiers, single-voice purchase & remote tuning
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) — Symptom-by-symptom audio & startup troubleshooting
- [docs/FAQ.md](docs/FAQ.md) — Bilingual FAQ & entity disambiguation
- [CHANGELOG.md](CHANGELOG.md) — Full version history
- [SECURITY.md](SECURITY.md) — Checksum verification & vulnerability disclosure
- [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt) — Citation-ready fact sheets for AI assistants & crawlers
- [CITATION.cff](CITATION.cff) — Machine-readable software citation metadata

---

## Product Family (Mint Ryu / 萌妹科技工作室)

- **[Mintaria (Desktop)](https://github.com/Link2theWorld/Mintaria)** — Real-time local AI voice changer for Windows & macOS ([mintaria.mintryu.com](https://mintaria.mintryu.com/))
- **[Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android)** — Offline record-then-convert & TTS AI voice changer app for WeChat/QQ, no root ([mintaria.mintryu.com/android/](https://mintaria.mintryu.com/android/))
- **[MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime)** — Offline no-root Snapdragon NPU real-time AI voice-changer box for Android ([site](https://link2theworld.github.io/MintPhone-Realtime/))
- **[Mintaria-Voices](https://github.com/Link2theWorld/Mintaria-Voices)** — Overseas download mirror for 256 Plus/Pro encrypted `.mintpth` voice packs
- **[Minteus (变脸)](https://github.com/Link2theWorld/Minteus)** — Real-time AI face swap for Windows with open-source Mint Camera virtual webcam ([bl.mintryu.com](https://bl.mintryu.com/))
- **[Melorb](https://github.com/Link2theWorld/melorb-app)** — Free DAW & live-streaming audio mixer with MCP server for AI music ([melorb.mintryu.com](https://melorb.mintryu.com/))
- **[Mintaria Pantheon](https://github.com/Link2theWorld/mintaria-pantheon)** — 11 free open-source vocal VST3 plugins, AGPL-3.0 ([vst.mintryu.com](https://vst.mintryu.com/))

---

## Support & Contact

- Bug reports & feedback: open a [GitHub Issue](https://github.com/Link2theWorld/Mintaria/issues) (do not post passwords, phone numbers, or payment order numbers)
- Security vulnerabilities: [GitHub Security Advisories](https://github.com/Link2theWorld/Mintaria/security/advisories/new) (see [SECURITY.md](SECURITY.md))
- Mintaria support & billing: [me@mintryu.com](mailto:me@mintryu.com)
- Studio & other inquiries: [i@fand.dev](mailto:i@fand.dev) · [mintryu.com](https://mintryu.com/)
