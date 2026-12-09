# StreamSoundCast: Audio streaming between two Windows PCs over LAN

**English** · [Русский](README.ru.md)

StreamSoundCast is a two-way LAN audio mixer for Windows. Stream system audio or the sound of a single application to a second PC, with the microphone on a separate channel. Both computers can send and receive audio at the same time, with separate volume and mute controls.

**[Download for Windows x64](https://github.com/daniilsiri/StreamSoundCast/releases/latest)** · [Project website (Russian)](https://daniilsiri.github.io/StreamSoundCast/)

![StreamSoundCast mixer with separate send and receive controls for PC audio and microphone](docs/screenshots/mixer.png)

## What you can do

- **Stream PC audio over a local network.** Capture the full Windows mix, a specific output device, or audio from a single app.
- **Send game audio from a gaming PC to a streaming PC.** Select the game as the audio source to leave unrelated apps and system notifications out of the stream.
- **Send a microphone separately.** Adjust or mute the mic without changing the computer-audio level.
- **Receive audio while sending it.** Each PC can control its outgoing and incoming audio independently.

## How to stream audio between two PCs

1. Download the Windows x64 installer from [GitHub Releases](https://github.com/daniilsiri/StreamSoundCast/releases/latest) and install it on both computers. Connect both PCs to the same local network.
2. Click **Connect** and select the other PC. If it does not appear, click **Connect by IP**. Find the receiving PC’s IPv4 address under **Settings → Local network**.
3. Compare the six-digit pairing code on both screens and click **Code matches** on both PCs.
4. Open **Settings → Audio** to select the source, microphone, and playback devices. Microphone sending is off at first launch; turn it on in the mixer if you need it.

![Audio settings for capture sources and playback devices](docs/screenshots/audio-settings.png)

The mixer shows audio device names and connection quality. Switch the UI language or theme in **Settings → Appearance**. The interface is available in English, Russian, German, Spanish, and French.

## Requirements and troubleshooting

- **Can I capture one application?** Per-app audio capture and exclusion of StreamSoundCast’s own process require Windows build 20348 or newer. If process exclusion is unavailable, the app falls back to standard WASAPI loopback and pauses incoming playback to prevent feedback.
- **What if the other PC is not detected?** Try **Connect by IP** and allow StreamSoundCast through Windows Firewall on the Private profile. It uses TCP 45800 for control, UDP 45801 for audio, and UDP 45802 for discovery.
- **Why does incoming playback pause when capturing an output device?** StreamSoundCast pauses playback if the selected capture and incoming playback devices are the same, to avoid sending audio back to the other PC. Select a different playback output to send and receive simultaneously.
- **What about echo or duplicate audio?** During system audio capture, StreamSoundCast suppresses copies of incoming audio returned by third-party virtual mixers. The microphone uses Windows acoustic echo cancellation on compatible devices.
- **Does the audio go through the internet?** No. Audio travels over your local network. Internet access is used to download the app and check for GitHub Releases.

## Updates

StreamSoundCast checks for releases on startup. Use **Settings → Updates** to check again or install an available update. The updater verifies the installer signature. To upgrade from 0.1.x, run the new installer once; the app loads your saved settings.

## Build from source

Install stable Rust, Node.js, CMake, Visual Studio Build Tools with C++ support, and WebView2. Run these commands from the repository root:

```powershell
npm ci
npm run tauri dev
```

Build without packaging an installer:

```powershell
npm run tauri build -- --no-bundle
```

Run the codec, packet, buffering, and pairing tests without the UI:

```powershell
cargo test --locked --no-default-features --lib --manifest-path src-tauri/Cargo.toml
```

## Architecture

- `src/` contains the React and TypeScript mixer UI, using Zustand for state.
- `src-tauri/src/audio.rs` runs WASAPI capture and playback on worker threads with separate COM contexts.
- `src-tauri/src/media.rs` manages independent Opus encoders and decoders. Audio packets travel over UDP, with Opus packet-loss concealment.
- `src-tauri/src/network.rs` handles discovery, pairing, encrypted TCP control, and reconnects. The reconnect key stays in memory until a normal disconnect or exit.
- `src-tauri/src/protocol.rs` defines packet headers, X25519-based key derivation, authentication, and ChaCha20-Poly1305 encryption.

The mixer’s RTT reading is network round-trip time, not end-to-end audio latency. The 50–100 ms end-to-end figure is a design target that requires measurement on two physical PCs. The app supports one active session per computer.

## Release checklist

1. Update the versions in `package.json`, `src-tauri/Cargo.toml`, and `src-tauri/tauri.conf.json`.
2. Set `TAURI_SIGNING_PRIVATE_KEY` and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` in the local build environment, using the signing key that matches the public key in the app configuration. Run `npm run tauri build`.
3. Run `node scripts/release-manifest.mjs <path-to-setup.exe>`. The script writes `latest.json` beside the installer and its signature.
4. Publish the installer, its `.sig`, and `latest.json` in a GitHub Release tagged `vX.Y.Z`, then mark it as the latest stable release.
