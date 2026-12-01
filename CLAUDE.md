# HoldFast Vault / dgb-coldprep — working notes

Air-gapped cold-storage prep, DigiByte first. Two parts:

- **`dgb-coldprep`** (`src/` → `dist/`): the CLI and the single-file web page.
  `src/core.js` holds all key derivation and checks; `src/cli.js` the
  terminal ceremony; `src/web/` the browser version; `src/monero.js`,
  `src/qr.js` as named.
- **HoldFast Vault OS** (`os/`): a Buildroot image for Raspberry Pi 3 B/B+,
  4 B and 400 that boots straight into the ceremony, with no network stack,
  no shell and nothing written to disk. Menu: `os/board/holdfast/rootfs-overlay/usr/bin/holdfast-session`.

Read `README.md`, `ROADMAP.md` and `os/README.md` (which has the hardware
checklist and its results) before starting work.

## Commands

```sh
npm ci --ignore-scripts
npm test              # unit tests + end-to-end ceremony against dist/
npm run build         # regenerate dist/ and dist/SHA256SUMS
npm run verify-dist   # CI's check that dist/ is exactly what src/ builds
os/build.sh rpi|qemu  # Buildroot image, ~15 GB disk; CI normally does this
```

**After any change under `src/`, run `npm run build` and commit `dist/`**:
the tests run against `dist/`, and CI fails if it does not match `src/`.

## CI

- `ci.yml`: unit tests on several Node versions, plus the dist check.
- `os-image.yml`: builds the Pi image and a QEMU image, then boot-tests the
  QEMU one over the serial console (`os/test/qemu-boot.py`). About 25 minutes.
  Runs on any push touching `os/**` or `dist/**`, and **cancels an
  in-progress run on the same branch**, so don't push mid-build if you need
  that run's result. The Pi image is the `holdfast-vault-rpi` artifact.

## Things that have bitten us

- The QEMU test must decode serial output as a stream (incremental UTF-8
  decoder). Serial reads split multi-byte characters.
- Seed-word leak checks must compare against JSON *values*: BIP39 words such
  as `label`, `index`, `account`, `network`, `change` and `watch` are also
  kit keys or fixed strings.
- Test dice must look random: the CLI refuses patterns (`diceProblem` in
  `core.js`). Use the SHA-256-based `fairRolls` helper in the tests, never
  `123456...` or `654321...`.
- The Pi's HDMI console (`TERM=linux`) has no dashes, ellipses or check
  marks; `plain()` in `cli.js` swaps them. The shell menu writes ASCII only
  (the `·` in its banner does render).
- Prompts in tests: match `Dice rolls (`, not `Dice rolls`; an error
  message also starts with "Dice rolls".
- The kit export refuses anything but FAT/exFAT on the stick's first
  partition. Do not make it look for other FAT partitions: on an installer
  stick that is the boot (ESP) partition.
- Image builds are not reproducible yet. Compare raw `.img` hashes, never
  `.xz`.

## Hardware testing

A Pi 3 B+ is the first target. Writing the SD card or a stick needs root and
is done by the user from a real terminal, not by Claude. Desktops auto-mount
SD cards read-write, so unmount before any raw-byte comparison. Any seed
shown in a photo, or made from typed-in dice, is a test seed: never fund it.

## Conventions

- DigiByte is the default and always listed first; BTC, LTC, DOGE and XMR
  follow in that order.
- Only public data (addresses, xpubs, descriptors, the Monero view key on
  request) may leave the device; secrets never touch disk.
- Dependencies stay minimal and audited (`@noble`, `@scure`, `qr`), pinned
  exactly.
