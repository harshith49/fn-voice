# FlowVoice 🎙️

### Speak naturally. Write at your cursor. Turn ideas into prompts.

FlowVoice captures your speech with bundled, offline Whisper recognition, cleans up the transcript, and pastes the result where you were working. On macOS, **hold Fn/Globe, speak, and release**. The Windows portable preview uses **hold F8**.

Inspired by the hold-to-dictate experience of Wispr Flow, this independent project brings together everyday dictation and voice-written prompts. Both downloads include their offline recognizer and English model, with no API key or usage charge.

[![Download DMG](https://img.shields.io/badge/Download-v1.0.16%20DMG-blue)](https://github.com/harshith49/fn-voice/releases/download/v1.0.16/FlowVoice-v1.0.16-apple-silicon.dmg)
[![macOS](https://img.shields.io/badge/macOS-14%2B-black)](https://github.com/harshith49/fn-voice/releases/latest)
[![Architecture](https://img.shields.io/badge/Architecture-Apple%20Silicon-orange)](https://github.com/harshith49/fn-voice/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## Download & Install — macOS

**[Download FlowVoice v1.0.14 for Apple Silicon](https://github.com/harshith49/fn-voice/releases/download/v1.0.16/FlowVoice-v1.0.16-apple-silicon.dmg)**

For Apple Silicon Macs (M1 or newer, including M4), running macOS 14 or later. No cloning, compiler, or source checkout is needed.

Use the download link above. GitHub's **Code → Download ZIP** and **Source code** links download repository files, not the application. The installer filename must end in **`.dmg`**. Open that file, then drag **FlowVoice** onto **Applications** in the window that appears.

1. Download and open the DMG.
2. Drag **FlowVoice** into **Applications**.
3. Eject the DMG. Open the copy in **Applications**, not the one inside the DMG.
4. Follow the first-launch steps below if macOS displays a security warning.
5. Grant **Accessibility**, **Microphone**, and **Speech Recognition** access when prompted.
6. Click an editable text field, hold **Fn/Globe**, speak after the recording HUD appears, and release.

### First test on another Mac (including M4)

1. Quit older copies, replace FlowVoice in Applications with v1.0.14, eject the DMG, and launch the Applications copy.
2. Enable **FlowVoice** under **System Settings → Privacy & Security → Accessibility** and **Microphone**. These permissions must be granted separately on each Mac. If Accessibility is enabled but FlowVoice reports denied, remove its old entry, add the Applications copy again, enable it, and restart FlowVoice.
3. In FlowVoice Settings, select **Offline Whisper (bundled)** and leave **Reduce microphone background noise** off. Apple Speech Recognition permission is only needed for the optional Apple engine and fallback.
4. Select **Voice-to-Prompt**. Use **Tap to Speak** in the Dashboard, say “Fix the login button. Do not remove rate limiting,” then click **Stop Recording**. The test box should show a Task section containing both sentences and an Approach section.
5. Repeat by holding **Fn/Globe** instead of clicking Tap to Speak. If macOS opens emoji, Dictation, or changes the input language, set **System Settings → Keyboard → Press Fn/Globe key to → Do Nothing**. See [Apple's Keyboard settings guide](https://support.apple.com/en-mn/guide/mac-help/-kbdm162/mac).
6. Click an editable field in Notes, Codex, or your preferred app, hold Fn through the phrase, and release. Review the inserted prompt before submitting it.

If Tap to Speak works but Fn does not, check Accessibility and conflicting keyboard/dictation tools. v1.0.15 accepts Fn events from more keyboard event sources while still filtering out unrelated key codes. Some external keyboards handle Fn internally and do not send a macOS Fn event; use the Mac's built-in keyboard or Tap to Speak to isolate this. If neither test hears your voice, select the correct microphone under **System Settings → Sound → Input** and check its input meter. If the Dashboard shows the result but another app does not receive it, use History or Paste Last Transcript and check that the target field accepts typing.

### First launch: “FlowVoice Not Opened”

This release is ad-hoc signed but **not Apple-notarized**. macOS may show “Apple could not verify FlowVoice is free of malware” even though the DMG downloaded successfully. Only continue if you downloaded it from this repository and trust it; you can compare the DMG's SHA-256 checksum below.

1. In the warning, click **Done** (not **Move to Bin**).
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside FlowVoice, authenticate if asked, then click **Open** in the confirmation dialog.
4. Open FlowVoice from **Applications**. You should not have to repeat this for the same installed copy.

If **Open Anyway** is missing, try opening the Applications copy once more, then return to Privacy & Security soon afterward. If you chose **Move to Bin**, reinstall FlowVoice from the DMG and repeat the steps. Do not disable Gatekeeper globally or run a quarantine-removal command. See [Apple's guidance on opening an unnotarized app](https://support.apple.com/en-us/102445).

| Release | Details |
| --- | --- |
| Version | 1.0.16 |
| Platform | macOS 14 or later |
| Architecture | Apple Silicon / arm64 |
| Installer | `FlowVoice-v1.0.16-apple-silicon.dmg` |
| Size | 62,767,653 bytes |

**SHA-256**

```text
743499509f8dde51489a214051c0c13f5c8ecf8d211dfa99a3813c4e3ae4f490
```

## Download & Install — Windows portable preview

**[Download FlowVoice v1.0.12 for Windows x64](https://github.com/harshith49/fn-voice/releases/download/v1.0.12/FlowVoice-v1.0.12-windows-x64.zip)**

The Windows preview remains v1.0.12. The v1.0.16 release updates the Mac app.

Requires Windows 10/11 on an Intel/AMD x64 processor with AVX2. The ZIP includes the .NET runtime, recognizer, and model. No developer tools or source checkout are needed.

1. Download the ZIP, choose **Extract All**, and keep its files together.
2. Open **FlowVoice.exe**. It is unsigned; only approve SmartScreen if you trust this download.
3. Allow desktop microphone access in **Windows Settings → Privacy & security → Microphone**.
4. Focus an editable text field, **hold F8**, speak, and release.
5. Choose your mode and save one vocabulary term or pronunciation mapping per line.

F8 is reserved while FlowVoice is running. Windows Fn behavior varies by keyboard, so this build uses F8. Administrator apps or protected fields can reject automatic paste; use **Copy last result** if necessary. The preview supports dictation modes, recognition vocabulary, last-result copying, and clipboard restoration. Mac features such as the floating HUD and searchable history are not included in this preview.

The Windows build passed automated recognition and text-rule tests on a Windows runner. Real microphones, F8 interaction, and paste into third-party apps still require testing on a Windows PC. Windows ARM64 is not tested. The Windows ZIP checksum is included in the release notes.

Windows ZIP SHA-256: `fa113eeec45f56d140b7f2948b9f56b0f0a2182842bb2a01cb5fd4955cd7b7c0`.

## What You Can Do

### Dictate messages, notes, and instructions

Use **Smart Dictation** to turn speech into cleaned text. The built-in formatter handles common filler words, spacing, capitalization, spoken punctuation, and spoken list markers. For example, saying “new paragraph” inserts a paragraph break, while “bullet point” starts a bullet.

These are rule-based formatting features; they do not promise the full grammatical understanding of an AI model.

### Write prompts for Codex and other AI apps

Use **Voice-to-Prompt** to speak an instruction and insert a formatted prompt into your AI app. On Mac v1.0.16, local templates add relevant guidance for fixes, coding, writing, summaries, and translation. No API key or model download is required for prompt formatting.

For example, say:

> Fix the login button. Do not remove rate limiting.

FlowVoice preserves your instruction and adds relevant guidance:

```text
Task:
Fix the login button. Do not remove rate limiting.

Approach:
Identify the cause. Preserve all stated constraints, make only authorized corrections, verify the result, and state anything you could not verify.
```

Review and submit the prompt in Codex or your chosen AI app. FlowVoice prepares the instruction; the receiving app executes it.

Repeated Task headers are removed. Prompt cleanup preserves quoted text, code, paths, URLs, numbers, and negations. Already supplied Approach instructions are kept. The guidance comes from local rules, so it does not rewrite your request using a generative model or invent product requirements.

### Let Auto Detect choose the format

**Auto Detect** uses spoken instruction patterns to choose between ordinary dictation and prompt formatting. You can select either mode explicitly when you want predictable behavior.

## How It Works

```mermaid
flowchart TD
    A[Focus an editable text field] --> B[Hold Fn / Globe]
    B --> C[Capture microphone audio\nShow recording HUD]
    C --> D[Release Fn / Globe]
    D --> E[Transcribe speech]
    E --> F{Selected mode}
    F -->|Smart Dictation| G[Clean and format text]
    F -->|Voice-to-Prompt| H[Format a prompt locally]
    F -->|Auto Detect| I[Detect instruction intent]
    I --> G
    I --> H
    G --> J[Paste into the captured editor]
    H --> J
    J --> K[Save transcript in local history]
```

## Features Built Into the App

| Feature | What it provides |
| --- | --- |
| Fn/Globe push-to-talk | Hold to record, release to transcribe; short-hold protection and filtering for unrelated or synthetic key events |
| Floating HUD | Recording waveform, processing state, completion feedback, and errors without becoming the key window |
| Menu-bar controls | Access to modes, Dashboard, Settings, History, and Paste Last Transcript |
| Focus-aware insertion | Capture the target application and editor before recording, then paste through the editor's normal input path |
| Permission handling | Live permission refresh, a working Check Again action, and restart/recovery instructions |
| Local history | Review, search, and copy previous dictations and prompts |
| Formatting settings | Control filler removal and capitalization |
| Personal vocabulary | Guides recognition and cleanup in every mode; supports pronunciation mappings such as `flow voice => FlowVoice` |

Insertion depends on the target editor accepting Accessibility updates or paste events. Keep the cursor in the field where you want the result.

## Speech & Processing Options

### Vocabulary and room noise

Add your words under **Settings → Prompt Intelligence → Personal Vocabulary** on Mac, or the vocabulary box on Windows. Entries such as `FlowVoice` also match “flow voice”; explicit mappings such as `code x => Codex` handle other pronunciations. Vocabulary now guides transcription, rather than only changing the final capitalization, and applies in Auto Detect too.

Mac background-noise reduction is off by default because Apple's voice processing can suppress microphone input on some setups. If upgrading from an older release and your microphone captures silence, turn off **Reduce microphone background noise** and restart FlowVoice. Windows uses its microphone and system audio enhancements rather than Apple's processing.

These features do not identify a particular speaker. Nearby conversations or TV speech can still be transcribed. A close microphone or headset helps separate your voice; this release does not claim to reject every other person's speech.

The default path uses bundled **Whisper base.en (quantized)** and local rule-based formatting. The app contains no cloud-provider code, API-key field, or network transcription path. There is no API key, subscription, per-minute charge, or runtime model download. The bundled model targets English. If Whisper labels audible speech as non-speech, FlowVoice can retry with Apple's on-device recognizer; it will never switch to an online recognizer. You can also select Apple On-Device as your main engine in Settings.

Voice-to-Prompt formats your spoken words into a short instruction for the target app. It does not generate the answer itself. Empty audio and labels such as `[BLANK_AUDIO]`, `(Humming)`, and `(Singing in foreign language)` are not inserted or saved as prompts.

## Recent Improvements

- Mac v1.0.16 defaults to bundled offline Whisper, races it with Apple recognition when Apple is selected, and accepts Fn key events from more keyboard event sources.

- Mac v1.0.16 defaults to raw microphone capture, falls back to bundled Whisper when Apple recognition is unavailable or fails, and avoids redundant recognition retries.
- Removed the fixed 150 ms paste wait when the target app is already active. Voice-to-Prompt better preserves decimal corrections, URLs, file paths, quoted text, and coding intent.
- Mac v1.0.13 adds reliable Voice-to-Prompt templates and fixes quiet or brief speech being discarded when a recording contains pauses. A single brief click still does not qualify as speech.
- Added a standalone Windows x64 preview with F8 hold-to-talk and offline recognition.
- Applied personal vocabulary during recognition and Auto Detect, including explicit pronunciation mappings.
- Added optional native microphone noise reduction on Mac; restart to apply changes.
- Keeps the Whisper model loaded between recordings and uses Metal acceleration through private local process pipes. No server, network endpoint, or API key is required.
- Recognizes polite editing instructions, corrects spoken numeric self-corrections, and avoids prompt mode when an ordinary sentence merely mentions a command.
- Reuses the prepared microphone setup and starts capture before editor lookup. Uses faster single-candidate Whisper decoding and prevents App Nap during transcription.
- Removed the Fn hold delay and limited editor focus lookup to 100 ms so slow apps do not block microphone startup.
- Fixed permission-screen actions that could silently fail under SwiftUI's app delegate wiring.
- Added diagnostics from the actual running app instead of relying on a terminal permission check.
- Removed conflicting hotkey monitoring paths and tightened Fn event filtering.
- Prevented new recordings from interrupting an active transcription.
- Made Voice-to-Prompt work without credentials and clarified what it inserts.
- Removed temporary WAV-file processing from Apple recognition by passing audio in memory.
- Added installation-location guidance to avoid permission mismatches between app copies.
- Switched insertion to ordinary paste for native, browser, and Electron editors, including Antigravity-style input fields.
- Bundled an offline Whisper engine and model in the DMG; removed the separate server/CLI requirement.
- Removed cloud-provider and API-key code; recognition and prompt formatting now stay local.
- Filtered empty audio and non-speech labels before they can become prompts or history entries.
- Verified the DMG's integrity, mount behavior, bundle signature, and an offline sample transcription.

Physical dictation behavior and latency vary by microphone, recognition engine, language, and target app. The model is prepared at launch and reused for later recordings. During preparation, or if that worker fails, a CPU-only transcription process handles speech without loading Metal. No benchmark claim against Wispr Flow is made.

## If Text Does Not Appear

1. Confirm you launched `/Applications/FlowVoice.app`, rather than a copy in the DMG or another folder.
2. Check the permission indicators in FlowVoice's Dashboard.
3. If macOS shows Accessibility enabled but FlowVoice reports denied, remove the old FlowVoice permission entry, add the installed Applications copy, enable it, and restart.
4. Click into the target text field again and hold Fn through the whole phrase.
5. Use **Paste Last Transcript** or copy the text from **History** if the editor rejects automatic insertion.
6. If the recording HUD does not react to your voice, check **System Settings → Sound → Input** and select the microphone you intend to use. Empty or non-speech recordings are deliberately not inserted.

## About Me

Hi, I'm **Harshith Puvvada**, the creator of FlowVoice. I built this project around an everyday idea: getting thoughts into an app should feel as direct as saying them out loud.

FlowVoice brings together two workflows I wanted in one place—quick dictation and speaking instructions into an AI coding assistant. Building it has meant working through the details that make a desktop tool useful: keyboard events, microphone capture, speech recognition, macOS permissions, editor focus, text insertion, and a downloadable installer.

My goal is to keep improving a tool that feels simple while you use it, even when the engineering behind it is anything but simple.

**[Find me on GitHub → @harshith49](https://github.com/harshith49)**

## Repository & License

This public repository contains the download README and [MIT License](LICENSE). Installers are published as GitHub Release assets. The implementation source and its development history are maintained in a separate private repository.

Copyright © 2026 Harshith Puvvada. Distributed under the **MIT License**.

FlowVoice is an independent project and is not affiliated with Wispr Flow.
