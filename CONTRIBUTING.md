# Contributing to CalendarPlus

Thanks for taking the time to improve CalendarPlus. This repository contains the
Windows desktop app, its per-user installer, and the Fabric mod for Minecraft
1.21.11.

## Before you start

- Use Windows 10 or newer for desktop work.
- Install Rust 1.85 or newer (`rustup default stable`), Java 21, and Git.
- Gradle is provided through the wrapper in `minecraft-mod/`; do not install a
  separate Gradle version.
- Never commit OAuth client secrets, Google tokens, pairing tokens, local
  databases, or build logs. CalendarPlus never ships Google credentials.

## Build and test

Desktop:

```powershell
cd desktop
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release
```

Installer. The installer embeds `dist/calendarplus.exe`, so build and copy the
desktop release binary first:

```powershell
cd installer
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo build --release
```

Minecraft mod:

```powershell
cd minecraft-mod
.\gradlew.bat build --no-daemon --console=plain
```

The runnable mod jar is written to `minecraft-mod/build/libs/`.

## Translations

The desktop interface uses Fluent catalogs in `desktop/locales/`:

- `en-US` (reference catalog)
- `pt-BR`
- `pt-PT`
- `en-GB`
- `en-AU`
- `zh-CN`

Rules:

1. Every catalog must contain exactly the same message keys as `en-US`. The
   `every_locale_has_the_same_keys` test enforces this.
2. Never show a raw key such as `settings-title` in the interface. Add the key
   to all six catalogs before using it.
3. Keep placeholders such as `{ $count }` identical in every language.
4. `en-GB` and `en-AU` use British spelling and local wording, not a copy of
   `en-US`.
5. Run `cargo test` after changing any catalog.

Mod translations live in
`minecraft-mod/src/main/resources/assets/calendarplus/lang/`. Keep `en_us.json`
as the reference and update all shipped locales.

## Code guidelines

- Keep the desktop free of Electron, JavaScript, and TypeScript. The UI is
  painted with `egui`; dependencies must remain Rust.
- Keep the mod client-side only. It must not require server installation.
- The sync server binds to `127.0.0.1` only. Do not add remote bind addresses,
  telemetry, analytics, or automatic uploads.
- Store secrets in Windows Credential Manager through `keyring`; never in the
  SQLite database or plain files.
- Preserve the JSON field names in the Minecraft protocol. Changing them is a
  protocol version change.
- Match the existing formatting. Run `cargo fmt --all` before committing.
- New behavior should include a focused test where practical. Date math,
  recurrence expansion, locale parity, and protocol serialization are good
  candidates.

## Commits and pull requests

- Write short, imperative commit subjects, for example
  `Add week-start override to settings`.
- Describe user-visible changes and test commands in the pull request.
- Do not include generated binaries, `target/`, `build/`, `.gradle/`, or logs.
- If a change needs a new external service or credential, document it in
  `docs/` and explain the setup in the pull request.
- By contributing, you agree that your contribution is licensed under the MIT
  License.

## Reporting bugs

Include the CalendarPlus version, Windows version, whether the desktop app or
the Fabric mod is affected, and the relevant lines from
`%APPDATA%\CalendarPlus\logs\calendarplus.log`. Remove tokens and personal
calendar contents before posting logs publicly.
