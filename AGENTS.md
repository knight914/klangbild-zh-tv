# AI deployment guide / 给 AI 的部署入口

Read README.md before acting. This is an unofficial Simplified Chinese derivative of hazymorning/Klangbild v2026.11.5 (MIT), not the original project. Preserve attribution and LICENSE.

## Goal
Deploy the APK on a user's own Android TV and pair it with the user's existing Home Assistant and Music Assistant. Do not deploy or replace HA/MA itself unless separately requested.

## Execution
1. Check Android >=9, reachable HA/MA and Sendspin TCP 8927. Discover actual addresses locally with user authorization; never copy tutorial placeholders as real addresses.
2. Download APK + SHA256SUMS from this repo's Releases; verify the exact checksum before install, and again on TV after file transfer if available. Installation, foreground switch and audible tests require appropriate user authorization.
3. Package is `io.github.hazymorning.klangbild.zh.debug`. Official English app is a different package. Preserve it until Chinese build is accepted. Separate package means separate first pairing. Never silently uninstall existing apps or clear data.
4. Use TV's current six-digit code and official local setup page. User performs Home Assistant OAuth login. Never request password in chat, extract existing app-private credentials, or print tokens.
5. Use a dedicated ordinary Music Assistant account/token. If an authorized admin session is available, issue a TV-only token through supported APIs. Otherwise explain the smallest user step. Paste directly into local pairing page, never logs, source or chat. HA OAuth and MA token are separate.
6. Select `This TV` / `此电视` + enable local playback. Identify the new pure Sendspin player by its actual runtime registration, rename clearly. Do not select old DLNA merely because it has the same display name.
7. Lyrics default off: enable Lyrics in quick settings or Information. Need timed LRC and duration. A source having plain lyrics does not establish synchronized TV lyrics.
8. Optional fallback display: primary `this_tv`, other rooms = actual online MA speaker entity, not arbitrary duplicate entity. Never infer hardware solely from historical entity_id.
9. Test sound, phone forward/backward seeking, timed lyrics, next track and volume individually. Do not call a run successful merely because a player is online or progress ticks. Record what is untested.
10. Play here Always permits background availability but not powered-off reception; do not promise arbitrary cross-app auto-launch or automatic power-on.

## Privacy and change discipline
No tokens, passwords, ADB keys, home IPs, entity maps, personal screenshots or production configs in repository, issues or build artifacts. Examples use placeholders. Remove only confirmed stale players, preserve groups/integrations/automations. Ask before public releases, destructive cleanup, shared-system changes or billable actions. Do not push default branch, force push or auto-merge: create a new branch. Never upload signing keys; same-package updates require consistent signing.

## Build
See `.github/workflows/build-zh.yml`; JDK21, pinned Gradle, Android 37.0. Release APK was built from `f27bc9bd` and verified in Actions run 46486321998. The release tag contains later documentation changes, not an APK rebuild; exact APK identity is SHA256SUMS. Never claim that later source changes are present in an older APK.
