# RustDesk Guide

## Project Layout

### Directory Structure
* `src/` Rust app
* `src/server/` audio / clipboard / input / video / network
* `src/platform/` platform-specific code
* `src/ui/` legacy Sciter UI (deprecated)
* `flutter/` current UI
* `libs/hbb_common/` config / proto / shared utils
* `libs/scrap/` screen capture
* `libs/enigo/` input control
* `libs/clipboard/` clipboard
* `libs/hbb_common/src/config.rs` all options

### Key Components
- **Remote Desktop Protocol**: Custom protocol implemented in `src/rendezvous_mediator.rs` for communicating with rustdesk-server
- **Screen Capture**: Platform-specific screen capture in `libs/scrap/`
- **Input Handling**: Cross-platform input simulation in `libs/enigo/`
- **Audio/Video Services**: Real-time audio/video streaming in `src/server/`
- **File Transfer**: Secure file transfer implementation in `libs/hbb_common/`

### UI Architecture
- **Legacy UI**: Sciter-based (deprecated) - files in `src/ui/`
- **Modern UI**: Flutter-based - files in `flutter/`
  - Desktop: `flutter/lib/desktop/`
  - Mobile: `flutter/lib/mobile/`
  - Shared: `flutter/lib/common/` and `flutter/lib/models/`

## Rust Rules

* Avoid `unwrap()` / `expect()` in production code.
* Exceptions:

  * tests;
  * lock acquisition where failure means poisoning, not normal control flow.
* Otherwise prefer `Result` + `?` or explicit handling.
* Do not ignore errors silently.
* Avoid unnecessary `.clone()`.
* Prefer borrowing when practical.
* Do not add dependencies unless needed.
* Keep code simple and idiomatic.

## Tokio Rules

* Assume a Tokio runtime already exists.
* Never create nested runtimes.
* Never call `Runtime::block_on()` inside Tokio / async code.
* Do not hide runtime creation inside helpers or libraries.
* Do not hold locks across `.await`.
* Prefer `.await`, `tokio::spawn`, channels.
* Use `spawn_blocking` or dedicated threads for blocking work.
* Do not use `std::thread::sleep()` in async code.

## Editing Hygiene

* Change only what is required.
* Prefer the smallest valid diff.
* Do not refactor unrelated code.
* Do not make formatting-only changes.
* Keep naming/style consistent with nearby code.

### Comments

* Avoid comments unless they explain a non-obvious reason, constraint, or workaround.
* Never restate what the code does; prefer clearer code instead.
* If the code is self-explanatory, add no comment.

### Be minimally invasive

* Prefer purely additive changes: layer new (`#[cfg]`-gated) blocks or new functions around existing code instead of restructuring it. The ideal diff for a fix adds lines and modifies/deletes none.
* Do not extract or reshape existing code just to enable your new code; look for a mechanism that leaves existing lines untouched (e.g. hide/show an existing object instead of refactoring its construction into a helper for rebuilding).
* Put new logic in self-contained functions in the module it belongs to (platform-specific logic in `src/platform/`, with `use` inside the function body to avoid churning shared import blocks). Call sites in shared files (`src/tray.rs`, `src/core_main.rs`, `src/server/connection.rs`, …) should be thin one-line hooks.

## Localization (`src/lang/*.rs`)

Each file is a `HashMap<key, translation>`. Layout:

* `template.rs` is the master list of every key. **Never edit it** as part of translation work.
* `en.rs` holds only the keys whose English display text differs from the key itself.
* Every other file (`de.rs`, `fr.rs`, …) carries the full key set; an untranslated entry has an empty value: `("key", "")`.

### Finding the English source for a key

When filling an empty entry, determine the source English text with this rule:

* If `key` exists in `en.rs` **with a non-empty value**, that value is the source text (look it up in `en.rs`).
* Otherwise the **key string itself is the source text** (the key is already plain English).

Then translate that source into the file's target language (infer the language from the file's existing non-empty entries / filename).

### Translation hygiene

* Only fill empty values. Never change keys, and never touch existing non-empty translations.
* Preserve placeholders (`{}`) and escape sequences (`\n`, `\"`) exactly as in the source.
* Do not translate brand or technical tokens: `RustDesk`, `Socks5`, `TLS`, `UAC`, `Wayland`, `X11`, `TCP`, `UDP`, `2FA`, `RDP`, `D3D`, etc.
* Copy URL values (e.g. `doc_*` keys) verbatim from `en.rs`.

### Adding new keys (feature work)

* New English-text keys use sentence case, not Title Case: `Use ID whitelisting`, **not** `Use ID Whitelisting`. Acronyms (ID, IP, 2FA…) stay uppercase. Legacy Title-Case keys (e.g. `Use IP Whitelisting`) stay as-is — do not rename them.
* Since the key itself is the English display text, a sentence-case key usually needs **no** `en.rs` entry; add one only when the display text must differ from the key (e.g. `*_tip` keys).
* Append each new key to `template.rs` (with `""`) and to every `src/lang/*.rs` file (translated, or `""` if unsure), at the end of the list.

## Cursor Cloud specific instructions

The base VM snapshot already has the full native toolchain baked in: system libs (gtk3, xcb, xdo, gstreamer, pulse, va/vdpau, alsa, openssl, autotools, nasm, clang/cmake), a prebuilt vcpkg tree at `$HOME/vcpkg` (`aom`, `ffmpeg`, `libvpx`, `libyuv`, `opus`, `libjpeg-turbo`, `mfx-dispatch` for `x64-linux`), Rust stable (updated past 1.83; the workspace tests pull `webrtc-util` which needs Rust ≥ 1.87), and `Xvfb`. The startup update script only refreshes the `libs/hbb_common` git submodule.

### Non-obvious gotchas

* **`VCPKG_ROOT` must be exported before any cargo build/test/clippy.** `libs/scrap/build.rs` reads it to find the vcpkg static libs. It is set in `~/.bashrc` (interactive shells), but non-interactive shells do not source that — run `export VCPKG_ROOT=$HOME/vcpkg` at the top of any build command. Without it the build fails with missing `libvpx`/`libyuv`/`aom` link errors.
* **The default C/C++ compiler must be gcc, not clang.** The base image's `cc`/`c++` alternatives were switched to gcc/g++ during setup because clang here cannot resolve `-lstdc++` (no standard `libstdc++.so` symlink), which breaks both vcpkg and the final link. If you hit `cannot find -lstdc++`, run `sudo update-alternatives --set cc /usr/bin/gcc && sudo update-alternatives --set c++ /usr/bin/g++`.
* **Default build = Sciter variant.** Plain `cargo build --locked` / `cargo run` build the deprecated Sciter UI (default features `use_dasp`). The current UI is Flutter (`--features flutter` + the `flutter/` SDK build, not installed here).

### Build / lint / test (mirrors `.github/workflows/ci.yml`)

* Build: `export VCPKG_ROOT=$HOME/vcpkg && cargo build --locked`
* Test: `cargo test --locked --workspace --no-fail-fast -- --skip test_get_cursor_pos --skip test_get_key_state` (~229 tests pass)
* Lint: `cargo clippy --locked` runs, but `scrap` has a **pre-existing** `#[deny(clippy::not_unsafe_ptr_arg_deref)]` error (`libs/scrap/src/x11/server.rs`), so clippy exits non-zero on unrelated changes — CI keeps clippy disabled for this reason. `cargo fmt --check` also reports pre-existing diffs.

### Running the app headlessly

RustDesk is a GUI remote-desktop app; it has no web UI. For headless verification use the CLI/server roles of `target/debug/rustdesk`:

* `--version`, `--build-date`, `--get-id` (generates the device ID + Ed25519 keypair in `~/.config/rustdesk/`).
* `--server` runs the background peer service and the rendezvous mediator (screen capture services want `DISPLAY`; start `Xvfb :99` and `export DISPLAY=:99`). To register against the public server, set `custom-rendezvous-server = 'rs-ny.rustdesk.com'` and `allow-websocket = 'N'` in `~/.config/rustdesk/RustDesk2.toml`.
* **The Sciter GUI does not run on this toolchain.** `rustdesk` with no args opens the Sciter window and panics (`trying to construct an enum from an invalid value 0x84`): the pinned `rust-sciter` FFI is ABI-incompatible with Rust ≥ 1.78's i128 layout change (CI builds Sciter with Rust 1.75 — see `SCITER_RUST_VERSION` in `flutter-build.yml`), which conflicts with the ≥ 1.87 the tests need. Use the Flutter UI or the CLI/server roles instead.
