# Capta for VioletOS

Capture everything, decide once, act by context. A native Rust app in Violet's own look. It works offline and asks for nothing: no network, no account, no permissions (`caps:` is empty).

<img src="evidence/next.png" width="240"> <img src="evidence/review.png" width="240"> <img src="evidence/item.png" width="240">

## What it does

- **Capture** keeps the keyboard up, so a full head is empty in a minute. Everything lands in the inbox.
- **Next actions by context** (home, phone, computer, errands, or your own), what is due first.
- **Waiting for** groups what others have to do by who has to do it.
- **Projects** shows everything open that belongs together.
- **Review** goes through every open item one card at a time, from what is due to what is for later.
- Every item done, moved in a review or deleted can be brought back with Undo.

## What it does not do yet

It keeps its own list: it does not sync with Capta for Android and iOS. It does not remind you, as VioletOS has no scheduled notifications yet.

## Install

Search for Capta in the Violet Store. Or, from source, copy `Cargo.toml`, `app.txt`, `manifest.txt` and `src/` into `apps/capta/` of a Violet Agent workspace and run `./build capta`.

## How it was checked

- Host tests with the Violet SDK cover the rules, the saved form and every page through the same path a finger takes. `VIOLET_PREVIEW=FOLDER cargo test` writes the pages as pictures.
- Built into the AArch64 QEMU image of VioletOS (`9dd1298`), opened from Home and used by touch; what was entered was still there after a restart ([picture](evidence/emulator.png)).
- Not checked on a handset.

If a saved file cannot be read, the app says so and never writes over it.

## License

[MIT](LICENSE). The release binary contains the VioletOS SDK (MIT), its fonts (Inter and Geist Mono, SIL OFL 1.1) and Rust crates under their own licences.
