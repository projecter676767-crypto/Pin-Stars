# Platform application readiness

## Repository contents

This repository is a .NET server emulator. Its `client/` directory contains only `settings_creator.py` and Python dependencies for generating an Android client settings file. It does not contain a game UI, rendering engine, input layer, or complete client source tree.

The server services can be built and hosted as backend processes. That does not produce an end-user game application.

## What can be packaged from this repository

- **Windows:** individual .NET server services can be published for Windows as backend executables or hosted services. This is useful for development and administration, not a playable client.
- **Android and iOS:** there is no client project here to compile for either platform. The settings generator writes a `libsettings.so` configuration artifact; it is not an Android app and cannot produce an iOS build.
- **Browser:** there is no browser client or web rendering layer in this repository. The admin panel is a separate Flet control panel, not the game.

## Requirements before creating game builds

1. Locate and verify the source project for the actual client (including its build files, UI, game rendering, and platform-specific networking).
2. Confirm the client source and game assets are authorized for the intended builds.
3. Choose build targets based on that client. If it is Unity, create Unity build profiles for Windows, Android, iOS, and WebGL. If it is another engine, use its platform export system.
4. Keep the ZOVserver backend in its own deployment configuration. The backend must not be bundled into a mobile app as a substitute for the client.
5. Test the client/server connection separately for each platform. The server uses custom TCP and UDP; browser support needs a compatible transport adapter, and the Codespaces configuration only forwards TCP.

Until the client source is available, platform build configuration would create empty shells rather than the game.
