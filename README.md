# BixGram for Android

BixGram is an independent, unofficial Android messaging client built from the Telegram Android open-source codebase. It connects to the Telegram network using the Telegram API and MTProto protocol while developing its own product identity and user interface.

> BixGram is not affiliated with Telegram. Telegram is a trademark of its respective owner.

## Project direction

- Android-native application based on the upstream Telegram Android architecture.
- Application ID: `com.zico.bixgram`.
- Visual direction: custom Liquid Glass interface.
- Default appearance: White Liquid Glass.
- Alternate appearance: Midnight Glass.
- Languages: Persian (RTL) and English (LTR).
- Core messaging compatibility remains the priority; experimental server-side features are out of scope for the initial client.

## Build prerequisites

Use the Android Studio and Android SDK/NDK versions required by the current source tree. Open the repository as an existing Gradle project.

Before distributing a build:

1. Obtain and configure an API ID and API hash for your own Telegram application, following the [Telegram API documentation](https://core.telegram.org/api/obtaining_api_id).
2. Replace the sample Firebase configuration with a Firebase project configured for `com.zico.bixgram`. Until then, Google Services integration is intentionally skipped when no matching Firebase client exists; Firebase-dependent features such as push notifications will not be configured.
3. Replace the sample signing keystore and credentials with a keystore that you control. Never ship a release signed with sample credentials.
4. Review privacy, permissions, and security settings before distribution.

## License and upstream obligations

This project is derived from Telegram's Android source code and remains subject to the upstream license and applicable notices. Publish corresponding source changes and retain required copyright and license notices when distributing derivative builds. See [LICENSE](LICENSE) and the upstream [Telegram Android repository](https://github.com/DrKLO/Telegram).

## Visual system

The Android source already includes Telegram's native glass rendering pipeline. BixGram uses that implementation as its foundation rather than simulating glass with static images:

- Floating bottom navigation uses the RenderNode-backed liquid-glass source on supported Android versions.
- Frosted and static fallbacks are retained for devices where the full effect is unavailable or disabled.
- The default palette is White Liquid Glass with a restrained ice-blue accent; the existing Android dark theme provides the Midnight Glass base.
- The launcher identity is an original abstract BixGram mark, not Telegram's paper-plane logo.

## Current development

Active work is performed on the `bixgram-development` branch. The `master` branch is kept unchanged while the BixGram identity and interface are developed.
