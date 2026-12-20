<p align="center">
  <img src="logos/Dictum_png.png" width="150" alt="Dictum logo" />
</p>

<h1 align="center">Dictum</h1>

<p align="center">
  Open-source, local-first voice dictation for Windows.
  <br />
  Hold a shortcut, speak naturally, and Dictum inserts polished text wherever your cursor is.
</p>

<p align="center">
  <img alt="Version 1.4.0" src="https://img.shields.io/badge/version-1.4.0-2563EB" />
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows11&logoColor=white" />
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8D8?logo=tauri&logoColor=white" />
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-2563EB" /></a>
</p>

<p align="center">
  <a href="#download-and-install">Install</a> ·
  <a href="#first-run">First run</a> ·
  <a href="#using-dictum">Usage</a> ·
  <a href="#long-dictation">Long dictation</a> ·
  <a href="#build-from-source">Build</a> ·
  <a href="#troubleshooting">Help</a>
</p>

<p align="center">
  <a href="https://github.com/Vkandil/dictum/releases/latest"><img alt="Download Dictum for Windows" src="https://img.shields.io/badge/Download-Windows%2010%20%7C%2011-2563EB?style=for-the-badge&logo=windows11&logoColor=white" /></a>
</p>

<p align="center"><sub>Free · Windows 10 &amp; 11 · installs in about a minute</sub></p>

<p align="center">
  <a href="https://github.com/Vkandil/dictum/blob/main/docs/media/dictum-launch.mp4" title="Watch the Dictum presentation video">
    <img src="docs/media/dictum-launch-poster.jpg" width="360" alt="Dictum presentation video: click to play" />
  </a>
  <br />
  <sub><a href="https://github.com/Vkandil/dictum/blob/main/docs/media/dictum-launch.mp4">▶ Watch the 50-second presentation video</a></sub>
</p>

> [!IMPORTANT]
> Dictum is a Windows-only desktop application. The supported target is 64-bit Windows 10 or Windows 11. The repository intentionally does not build or publish packages for other operating systems.

Dictum is a free, open-source Windows application that turns your voice into polished text wherever you type.

## What Dictum does

Press a global shortcut in any Windows application, speak, and Dictum:

1. Captures microphone audio in memory.
2. Converts it to provider-compatible 16 kHz mono audio.
3. Transcribes it through your chosen provider. Long recordings are split at natural pauses and transcribed in parallel, then reassembled — you never see the seams.
4. Optionally removes fillers, corrects grammar, and adapts tone.
5. Pastes the finished text at your cursor.

Or switch to **Live mode**, where your words appear as you speak them, straight into whatever you're typing in — no length limit, no waiting.

Dictum itself has no subscription fee. Hosted providers may charge for inference. You bring your own provider key and keep control of the account.

## Features

### Dictation

- System-wide Windows shortcuts
- Hold-to-talk, press-to-toggle, and double-tap Right Shift modes
- Live microphone meter and non-focusable recording HUD
- Automatic silence trimming and optional boost for quiet speech
- Live mode: words appear at your cursor as you speak, with no length limit
- Long recordings split at natural pauses and transcribed in parallel
- Automatic language detection or an explicit language hint
- Unicode-safe clipboard insertion with synthetic typing fallback
- Escape-to-cancel without inserting text
- Tray pause/resume and optional launch at Windows login

### Writing assistance

- Optional filler removal, punctuation, and grammar correction
- Spoken self-correction handling
- App-aware tone for chat, formal writing, and code editors
- Personal dictionary and provider context bias
- Exact-phrase voice snippets
- Command mode for “make it concise”, “translate to French”, and similar requests
- Assistant mode using “ask Dictum …” or “answer …”

### Privacy and control

- OpenRouter plus direct OpenAI, Groq, Mistral, ElevenLabs, Deepgram, AssemblyAI, Soniox and enterprise providers
- Native offline Whisper, Parakeet, Qwen, Moonshine and Nemotron models with managed downloads
- Custom OpenAI-compatible and whisper.cpp servers
- API keys stored in Windows Credential Manager
- Raw audio held in memory and never written to disk
- Optional local text history with configurable retention
- Optional provider zero-data-retention request
- Optional encrypted sync to your own HTTPS/WebDAV endpoint
- Data-only provider manifests that cannot execute third-party code
- Scriptable Windows CLI for PCM WAV transcription

## Requirements

For the installed application:

- 64-bit Windows 10 or Windows 11
- A working microphone
- Microsoft Edge WebView2 Runtime, normally already installed on supported Windows versions
- Internet access for hosted inference or for the initial local-model download
- A provider API key for hosted services; no account is needed for native local models

Dictum does not support Windows 7, 32-bit Windows, Windows on ARM, or Windows Server as an official target.

## Download and install

1. Go to the **[latest release](https://github.com/Vkandil/dictum/releases/latest)**.
2. Under **Assets**, download the Windows installer:
   - `Dictum_*_x64-setup.exe` is the recommended per-user installer.
   - `Dictum_*_x64_en-US.msi` is available for managed Windows deployment.
3. Verify the release checksum if one is provided.
4. Run the installer.
5. Open **Dictum** from the Start menu.

Only download Dictum from the official GitHub repository. The release workflow produces Windows NSIS and MSI packages only.

**Windows publisher signature:** installers are not Authenticode-signed. Windows may show an unknown-publisher warning or block installation under Smart App Control or managed policies. Automatic updates still use the project's Tauri cryptographic signature. See the [code signing policy](docs/code-signing-policy.md), [Windows security guidance](docs/windows-defender.md), and [privacy policy](PRIVACY.md).

**Local models:** model weights are downloaded separately from **On this computer** during setup. The installer includes the native engines; no Python, Docker or manually launched server is needed for the ten managed local presets. See [local models and hardware requirements](docs/local-models.md).

If a public release has not been published yet, use [Build from source](#build-from-source).

## First run

Onboarding handles all required setup without editing a configuration file.

### 1. Connect a provider

Two choices are visible first:

- **Start easily**: connect [OpenRouter](https://openrouter.ai/keys), the recommended route with one key for multiple transcription models.
- **On this computer**: download and verify a local model, then use it without an API key or inference bill.

**Explore other options** opens direct provider connections, the full local catalogue and compatible-server presets. Model choices and credentials are remembered per service. The interface language (English/French/system) is independent of the spoken language.

For a cloud connection, paste the key and click **Verify connection**. Make sure the provider account has inference credits or spending quota. A key check cannot guarantee that a particular model or paid request is available; the final dictation test verifies the complete path.

Keys are stored in Windows Credential Manager under service `com.dictum.app`, never in SQLite or `config.json`. A local model is loaded and checked before continuing. See the [local model guide](docs/local-models.md) for downloads, imports, licences and server setup.

### 2. Test the microphone

1. Select the same microphone that works in your other Windows applications.
2. Click **Test microphone** and speak. The meter should move; if it stays flat, try another device.
3. If Windows blocks access, enable:
   - **Microphone access**
   - **Let apps access your microphone**
   - **Let desktop apps access your microphone**

### 3. Choose a shortcut

Choose a suggested shortcut or click **Record shortcut** and press the combination you want. Dictum displays a readable confirmation and checks whether Windows or another application already owns it.

The default is `Ctrl + Shift + Space` in hold-to-talk mode.

### 4. Test dictation

On **Give it a voice**:

1. Click **Start test dictation**.
2. Speak while confirming that the signal meter moves.
3. Click **Stop & transcribe**.
4. Confirm that the complete result appears in the text box.

## Using Dictum

### Dictate text

The shortcut behavior depends on the selected mode:

| Mode | Start | Stop and transcribe |
| --- | --- | --- |
| Hold to talk | Hold the shortcut | Release the shortcut |
| Press to start/stop | Press once | Press again |
| Double-tap Right Shift | Double-tap Right Shift | Double-tap again |

Press `Escape` while recording to cancel. Dictum inserts nothing after cancellation.

After transcription, Dictum pastes at the active cursor using `Ctrl+V`. It restores the previous text or image clipboard content when possible. If clipboard insertion fails, it falls back to direct Unicode typing.

### Live mode

Instead of waiting for the transcript when you stop talking, Dictum can type your words at the cursor as you speak them. Choose it under **Settings → How your text appears → Live**.

| | Polished (default) | Live |
| --- | --- | --- |
| When text appears | When you stop speaking | While you speak |
| AI clean-up, snippets, dictionary | Yes | No |
| Length limit | Split internally, no visible limit | None at all |
| Shortcut behavior | Any | Press-to-toggle or double-tap only |

Live mode needs a compatible model: direct Mistral, OpenAI, Deepgram/Flux, ElevenLabs, AssemblyAI, Soniox, Cartesia or Amazon Transcribe, a compatible local server, or the native Nemotron streaming model. Its connection and model are configured separately from batch transcription. It cannot be combined with hold-to-talk — holding the shortcut keeps `Ctrl`/`Shift` pressed, and every character Dictum typed would arrive as a keyboard shortcut instead of text. Dictum enforces this in the interface and in settings validation, and moves you to press-to-toggle if you switch modes.

Because the text is inserted as it is recognised, there is no opportunity to rewrite the whole sentence afterwards — which is why AI formatting and snippet expansion are unavailable in Live mode. Vocabulary hints are sent when the selected streaming contract supports them. The Snippets and Dictionary pages say so while it is on.

### Long dictation

There is no recording length limit. In Polished mode, long recordings are split internally into provider-sized parts, cut at a natural pause rather than mid-word, transcribed in parallel, and reassembled in order. Nothing about the split is surfaced to you. In Live mode there is no splitting at all.

For the best result:

- Keep speaking at a consistent volume; natural pauses are fine and are used as cut points.
- Use a stable internet connection for hosted providers.
- Use the History page to confirm the complete stored transcript after insertion.

The automated suite includes a 75-second regression that decodes every generated WAV part and verifies that no captured sample is lost, plus a test that a chunk boundary lands on a pause instead of inside a word.

### Transform the previous dictation

The default command shortcut is `Ctrl + Shift + Period`:

1. Press the command shortcut.
2. Say an instruction such as “make it concise” or “turn it into bullet points”.
3. Press the command shortcut again.

Command mode replaces the most recent text block inserted by Dictum during the current session.

### Ask Dictum

Use command mode and start with `ask Dictum` or `answer`:

```text
Ask Dictum: explain this error in one sentence.
```

The answer is inserted at the cursor without replacing the previous dictation.

### Dictionary and snippets

- Add names, acronyms, products, and specialized vocabulary under **Dictionary**. They are sent to the transcription service as context so it spells them your way.
- Add reusable exact phrases under **Snippets**. Say the trigger anywhere in a sentence and it expands in place — “email me at my email” inserts the address mid-phrase.
- Example: `my email` → `name@example.com`.
- Edit a transcript from History to let Dictum learn corrected vocabulary. Only words that actually replace a misheard one are learned, so rephrasing a sentence doesn't fill your dictionary with noise.

Both are unavailable in Live mode; see [Live mode](#live-mode).

## Providers

| Provider group | Connection | Use case |
| --- | --- | --- |
| OpenRouter | One API key | Recommended; short model selection plus the complete STT catalogue |
| OpenAI, Groq, Mistral | Provider key | Direct transcription presets |
| ElevenLabs, Deepgram, AssemblyAI, Soniox | Provider key | Native batch and streaming adapters |
| Gladia, Speechmatics, Gemini, Cohere, Rev AI, Sarvam, Cartesia | Provider key | Additional native batch contracts |
| Azure Speech, Google Cloud Speech, Amazon Transcribe | Account credentials and region/resource | Advanced enterprise connections |
| On this computer | No key | Native downloadable models, offline after installation |
| My server | Optional key | OpenAI-compatible or whisper.cpp inference you run yourself |

The shared catalogue lives in [providers.json](src-tauri/catalog/providers.json). **Refresh catalogue** merges OpenRouter STT discovery into a local cache; existing configurations remain available if discovery fails. Streaming capability belongs to a specific model, not just a provider name.

The default hosted model is `mistralai/voxtral-mini-transcribe`.

Key validation confirms that the provider accepts the credential. It cannot confirm future inference balance. OpenRouter HTTP `402` means the account or key lacks credits or spending quota.

Provider pricing and retention policies can change. Review the provider's current terms before sending sensitive recordings. Dictum's zero-retention option requests supported privacy flags but cannot independently guarantee a third party's behavior.

### Self-hosted provider

Dictum expects:

- An HTTP or HTTPS base URL
- `POST /audio/transcriptions`
- An OpenAI-compatible multipart transcription response
- `POST /chat/completions` when AI formatting is enabled

The built-in local configuration defaults to:

```text
Endpoint: http://localhost:8000/v1
Model:    mistralai/Voxtral-Mini-3B-2507
```

Start the compatible inference server, then select **My server** and enter its endpoint and exact served model name. Alternatively, **On this computer** downloads and runs managed native models without an external server. See [local models and servers](docs/local-models.md).

### Custom provider manifest

The easiest method is **Settings → Transcription → My server**. A manual manifest can also be based on [examples/providers/openai-compatible.json](examples/providers/openai-compatible.json):

```json
{
  "id": "example-provider",
  "name": "Example OpenAI-compatible STT",
  "baseUrl": "https://api.example.com/v1",
  "transcriptionPath": "/audio/transcriptions",
  "chatPath": "/chat/completions",
  "models": ["example-transcribe-1"],
  "supportsRealtime": false,
  "requiresApiKey": true
}
```

Provider IDs may contain only ASCII letters, numbers, hyphens, and underscores. Built-in providers cannot be replaced.

## Privacy and local data

| Data | Windows location or behavior |
| --- | --- |
| API keys | Windows Credential Manager only |
| Raw microphone audio | Memory only during capture and transcription |
| Settings | Dictum's Windows application configuration directory |
| History, dictionary, snippets | Local `dictum.sqlite3` database |
| Provider manifests | `providers` inside Dictum's configuration directory |
| Optional sync | Argon2-derived AES-256-GCM encrypted document at your endpoint |

Run `dictum-cli config-path` to print the exact SQLite location for the current Windows user.

Dictum contains no analytics SDK, advertising SDK, remote font, crash reporter, or telemetry endpoint. The backend rejects raw-audio history storage. HTTP sync is allowed only on localhost; remote sync requires HTTPS.

See the [privacy policy](PRIVACY.md) for network connections and third-party services, and [SECURITY.md](SECURITY.md) for vulnerability reporting and supported-version policy.

## How it works

```mermaid
flowchart LR
    A[Windows global shortcut] --> B[In-memory microphone capture]
    B --> C[16 kHz mono and silence trim]
    C --> D{Mode}
    D -- Polished --> E[Split at a pause, transcribed in parallel]
    E --> F[Ordered transcript merge]
    F --> G[Snippets and optional AI formatting]
    G --> H[Windows clipboard or Unicode typing]
    D -- Live --> K[Streamed over WebSocket]
    K --> H
    H --> I[Focused Windows application]
    G -. optional .-> J[Local SQLite history]
    K -. optional .-> J
```

The React interface communicates with a Rust backend through Tauri commands and events. Rust owns microphone capture, global shortcuts, Windows Credential Manager access, provider requests, SQLite, text insertion, the tray, updater, and HUD.

### Repository structure

```text
.
├── src/                         React and TypeScript interface
│   ├── routes/                  Onboarding, dashboard, settings, history, HUD
│   └── lib/                     Tauri bridge, types, defaults, shortcut capture
├── src-tauri/                   Windows Rust backend
│   ├── src/audio.rs             Capture, level, trim, resample, long-audio chunks
│   ├── src/hotkey.rs            Windows global shortcuts
│   ├── src/transcribe/          Batch and realtime providers
│   ├── src/format.rs            Formatting, commands, snippets
│   ├── src/inject.rs            Windows clipboard and Unicode insertion
│   ├── src/store.rs             Settings, SQLite, providers, history
│   ├── src/keychain.rs          Windows Credential Manager
│   └── src/bin/dictum-cli.rs    Windows command-line client
├── examples/providers/          Example provider manifests
├── docs/                        Windows release documentation
└── .github/workflows/           Windows CI and release automation
```

## Build from source

### Prerequisites

Install on 64-bit Windows 10 or Windows 11:

1. [Git for Windows](https://git-scm.com/download/win)
2. [Node.js 22 LTS](https://nodejs.org/)
3. Current stable [Rust](https://www.rust-lang.org/tools/install) using the MSVC toolchain
4. [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**
5. [CMake](https://cmake.org/download/) and LLVM/libclang (needed to compile whisper.cpp bindings)
6. Microsoft Edge WebView2 Runtime

Rust can be installed from PowerShell:

```powershell
winget install --id Rustlang.Rustup
rustup default stable-msvc
```

Restart PowerShell after installing the toolchain, then verify:

```powershell
node --version
npm --version
rustc --version
cargo --version
```

### Clone and run

```powershell
git clone https://github.com/Vkandil/dictum.git
Set-Location dictum
npm ci
npm run desktop:dev
```

The first Rust compilation can take several minutes and downloads the pinned native Sherpa runtime. Native runtime DLLs and licence notices are bundled by the Windows build; model weights are downloaded separately in the app. Keep PowerShell open while Dictum runs; development logs appear there.

`npm run dev` starts only the browser interface with mock data. Use `npm run desktop:dev` for microphone, shortcut, tray, keychain, and insertion testing.

### Build Windows installers

```powershell
npm run desktop:build
```

The NSIS and MSI artifacts are written below:

```text
src-tauri\target\release\bundle\nsis\
src-tauri\target\release\bundle\msi\
```

Windows installers are distributed without an Authenticode publisher signature and can trigger SmartScreen or Smart App Control. Automatic updates use the existing Tauri signature, and installer checksums are published with each release. Authenticode signing is optional; when configured, it is verified before publication. See [docs/releasing.md](docs/releasing.md) and [docs/windows-defender.md](docs/windows-defender.md).

## CLI

Build the Windows CLI:

```powershell
cargo build --manifest-path src-tauri/Cargo.toml --release --bin dictum-cli
```

Examples:

```powershell
.\src-tauri\target\release\dictum-cli.exe transcribe .\recording.wav
.\src-tauri\target\release\dictum-cli.exe transcribe .\recording.wav --provider local --model mistralai/Voxtral-Mini-3B-2507 --endpoint http://localhost:8000/v1
.\src-tauri\target\release\dictum-cli.exe config-path
```

The CLI accepts PCM WAV input and prints the transcript to standard output. It reads the same non-secret settings and Windows credentials as the desktop app. `OPENROUTER_API_KEY` and `MISTRAL_API_KEY` can override Credential Manager for ephemeral automation.

To isolate CLI data during a test:

```powershell
$env:DICTUM_DATA_DIR = Join-Path $env:TEMP 'dictum-cli-test'
.\src-tauri\target\release\dictum-cli.exe config-path
```

## Development and validation

| Command | Purpose |
| --- | --- |
| `npm ci` | Install exact frontend dependencies. |
| `npm run desktop:dev` | Run the complete Windows application with hot reload. |
| `npm test` | Run frontend tests. |
| `npm run build` | Type-check and build the frontend. |
| `npm run desktop:build` | Build Windows NSIS and MSI packages. |
| `cargo fmt --manifest-path src-tauri/Cargo.toml -- --check` | Check Rust formatting. |
| `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings` | Run strict Rust linting. |
| `cargo test --manifest-path src-tauri/Cargo.toml --all-targets` | Run all Rust and long-audio tests. |
| `cargo audit --file src-tauri/Cargo.lock` | Check Rust dependencies for advisories. |
| `npm audit --omit=dev` | Check shipped frontend dependencies for advisories. |

Run every release gate from PowerShell:

```powershell
npm ci
npm run build
npm test
cargo fmt --manifest-path src-tauri/Cargo.toml -- --check
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path src-tauri/Cargo.toml --all-targets
cargo audit --file src-tauri/Cargo.lock
npm audit --omit=dev --audit-level=high
```

Close the running development app before the Rust tests; Windows otherwise keeps `dictum.exe` locked.

See [docs/windows-release-checklist.md](docs/windows-release-checklist.md) for the automated and real-hardware acceptance checklist.

## Troubleshooting

<details>
<summary><strong>The microphone meter does not move</strong></summary>

Select the intended microphone and click **Test microphone**, then speak: the meter should move. In Windows Settings, open **Privacy & security → Microphone** and enable microphone access for desktop applications. Close other software that may be holding the device exclusively.

</details>

<details>
<summary><strong>“No speech was detected”</strong></summary>

Speak for several seconds while watching the meter. Move closer to the microphone or enable Whisper mode for quiet speech. This message belongs to an actual voice test and does not block shortcut setup.

</details>

<details>
<summary><strong>A long recording is incomplete</strong></summary>

Long recordings are split internally and transcribed in parallel, so wait for the HUD to finish rather than assuming it stalled. If a hosted provider fails, check your network and the provider's status page. In Live mode there is no splitting at all, so it is worth trying if long dictations give you trouble. When reporting a bug, include the error shown in the HUD without any private transcript text.

</details>

<details>
<summary><strong>OpenRouter reports exhausted quota</strong></summary>

The key is valid, but OpenRouter returned HTTP `402`. Add credits, raise the key spending limit, or choose a self-hosted provider.

</details>

<details>
<summary><strong>The shortcut cannot be registered</strong></summary>

Windows or another application already owns it, or it conflicts with Dictum's command shortcut. Choose another suggestion or record a different combination.

</details>

<details>
<summary><strong>Transcription succeeds but text is not inserted</strong></summary>

Do not run the target application at a higher privilege level than Dictum. Try the alternate injection mode in Settings. The transcript remains available in History for copying while you diagnose insertion.

</details>

<details>
<summary><strong>The local provider cannot be reached</strong></summary>

Confirm that the endpoint includes `/v1`, the configured model exactly matches the served model, and `/audio/transcriptions` is available from the Windows machine running Dictum.

</details>

<details>
<summary><strong>`npm run desktop:dev` appears stuck</strong></summary>

The first Rust build may take several minutes. A successful command remains running until Dictum exits. If compilation fails, verify the MSVC Rust toolchain, C++ Build Tools, and WebView2, then rerun from the repository root.

</details>

When opening an issue, include:

- Windows version and build
- Dictum version or commit hash
- Provider and model, without the API key
- Exact reproduction steps
- Relevant terminal output with keys and personal text removed

## Contributing and security

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Dictum 1.x accepts Windows-focused changes; do not add non-Windows build targets, telemetry, raw-audio persistence, secret logging, or real credentials in fixtures.

Report security vulnerabilities privately using the process in [SECURITY.md](SECURITY.md), not through a public issue.

## Release status

Dictum is version 1.4.0. Releases are built from a clean checkout by GitHub Actions through **Windows Release → Run workflow**. The workflow prepares a draft with the Windows installers, Tauri updater signatures and SHA-256 checksums; the maintainer publishes it after review. Publishing the draft creates the version tag without starting a second build. Windows publisher signing is optional and its status is disclosed. See the [release checklist](docs/windows-release-checklist.md) and [simple publication guide in French](docs/github-publication.fr.md).

## License and acknowledgements

Dictum is available under the [MIT License](LICENSE).

Dictum is built with [Tauri](https://tauri.app/), [React](https://react.dev/), and Rust. The default hosted speech model is [Voxtral](https://mistral.ai/); native inference also uses whisper.cpp and sherpa-onnx. See [native notices](docs/licenses/README.md). Model weights and hosted services retain their own licenses and terms.

---

<p align="center">
  Voice dictation for Windows, with choice and control built in.
</p>
