# Pammy Flow for Windows

Download **PammyFlow.exe** from [the latest release](https://github.com/Testerinopapa/pammy-flow-downloads/releases/latest) and double-click it.

Follow the setup wizard (Welcome, installation progress, Finish). Leave **Open Pammy Flow** checked on the final page to launch the application. Setup adds desktop and Start menu shortcuts. It includes its runtime dependencies; no terminal, ZIP extraction, administrator permission or development tools are required.

Use your existing signed-in Google Flow session in Chrome or Edge. Enter a prompt, optionally select an image, and choose Generate & Download Video. Google login and security checks remain manual.

Settings and videos are stored under `%LOCALAPPDATA%\PammyFlow` and preserved during updates. Close Pammy Flow before updating.

This release is unsigned, so Windows SmartScreen may display a warning. Do not disable Windows security protections. Build and installation tests do not establish successful live video generation.

Each release includes an executable SHA-256 checksum and the exact corresponding FFmpeg/x264 source bundle and build recipe. This repository distributes application binaries and third-party sources only; the application source repository remains private.