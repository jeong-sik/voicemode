# Changelog

All notable changes to VoiceMode (formerly voice-mcp) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/2.0.0.html).

## [Unreleased]

### Changed

- **Default VAD aggressiveness raised to 3** (GH-248) - Level 2 caused ~93% false positive speech detection on MacBook Pro mics, preventing silence detection from triggering. Level 3 eliminates false positives while maintaining good speech detection.

## [8.2.1] - 2026-02-19

### Fixed

- **FastMCP 3.0 breaking change** - Pin FastMCP dependency to <3.0 to prevent installation failures caused by FastMCP 3.0.0 breaking changes ([#278](https://github.com/mbailey/voicemode/issues/278))

## [8.2.0] - 2026-02-14

### Added

- **STT Prompt for Vocabulary Biasing** - Set `VOICEMODE_STT_PROMPT` to hint Whisper on frequently misrecognized words (e.g., proper nouns, technical terms)
- **Claude Code Hooks CLI** (VM-618) - `voicemode claude hooks add/remove/status` to manage soundfont hooks without manual JSON editing
- **VoiceMode Connect Device Visibility** (VM-633) - WebSocket connection shows your device on the voicemode.dev dashboard with online/offline status
- **Latest Audio Symlinks** (VM-614) - `~/.voicemode/audio/latest-tts.*` and `latest-stt.*` symlinks for quick access to most recent recordings
- **VoiceMode Marketplace** - `claude install voicemode@voicemode` plugin distribution via marketplace
- **VoiceMode Connect Skill** (VM-595) - Bundled skill and documentation for remote voice via mobile/web clients

### Fixed

- **Soundfonts silently disabled for all users** - Hook receiver returned false when `VOICEMODE_SOUNDFONTS_ENABLED` was commented out (the default) instead of falling through to enabled
- **Whisper CoreML hang on M1 Max** (VM-640) - Startup timeout (120s) with auto-fallback to Metal-only when CoreML compilation hangs on incompatible hardware
- **webrtcvad broken with setuptools>=81** - Switched to `webrtcvad-wheels` fork which uses `importlib.metadata` instead of removed `pkg_resources`
- **Hook receiver not installed** (VM-621) - `voicemode claude hooks add` now installs the bash hook receiver and symlinks it correctly
- **Connect auto-enabled by default** (VM-633) - Changed `CONNECT_AUTO_ENABLED` to default false so devices don't appear on dashboard without opt-in

## [8.1.0] - 2026-02-02

### Added

- **VoiceMode Connect** (VM-549, VM-561)
  - Remote voice control via voicemode.dev mobile and web apps
  - `voicemode connect login` - OAuth authentication with PKCE flow
  - `voicemode connect logout` - Clear stored credentials
  - `voicemode connect status` - Check connection and auth status
  - `voicemode connect standby` - Wait for remote wake commands
  - Connect service for launchd - run at startup with `voicemode service connect enable`
  - Heartbeat thread keeps connection alive during standby

- **Agent Management** (VM-559, VM-589)
  - Multi-agent support with dedicated config directories per agent
  - `voicemode agent start <name>` - Start a named agent in tmux
  - `voicemode agent stop <name>` - Gracefully stop an agent
  - `voicemode agent status <name>` - Check agent state
  - `voicemode agent send <name> <message>` - Send message with auto-start
  - `--agent` option for standby to target specific agent on wake
  - `--wake-message` option for custom initial messages

### Fixed

- **Agent Reliability**
  - Send multiple Ctrl-C signals to reliably stop Claude Code
  - Poll for readiness before sending messages
  - Pass initial message directly to claude command
