# HoldFast Vault OS

A bootable image that turns a Raspberry Pi 3 or Pi 4 into a single-purpose,
air-gapped cold-storage device. Flash a card, power on, and the cold-storage
ceremony from this repository starts. There is nothing else on the device.

**Status: first bootable skeleton.** The userland is boot-tested in an
emulator on every build. The Raspberry Pi image is built by CI but has not
yet been confirmed on real hardware. Do not use it for real funds yet.

## What the image is

- **Built from pinned sources** with [Buildroot](https://buildroot.org): the
  Buildroot release, kernel, Pi firmware, toolchain and Node.js binary are all
  fixed by SHA-256, and the tool bundle is checked against `dist/SHA256SUMS`.
- **No way onto a network.** The kernel is built without TCP/IP, without any
  network device driver (Ethernet, Wi-Fi, USB network adapters, USB gadget) and
  without Bluetooth. No kernel modules are shipped, and no radio firmware is
  on the card. Wi-Fi and Bluetooth are also disabled in the boot firmware.
- **Runs from memory.** The whole system is packed inside the kernel image.
  The card has one read-only-in-practice boot partition and no root
  filesystem; nothing is written back, and you can remove the card after boot.
- **No login, no shell, no services.** Init starts one menu on the HDMI
  console. There is no serial console, SSH, or getty.
- **Dice are mandatory.** A freshly booted device has had little time to
  gather randomness, so the ceremony requires a full set of dice rolls, mixed
  with the system generator. Type them in any batch size: they add up, with a
  running count, and `u` takes back the last line. Rolls that are obviously
  typed rather than rolled (a repeating pattern, one favourite face) are
  refused.
- **DigiByte first, five chains.** One seed produces DigiByte, Bitcoin,
  Litecoin, Dogecoin and Monero wallets, shown one chain per screen with
  DigiByte leading.
- **Checks the room first.** Before a seed is shown or typed (new seed or
  recovery drill), a warning screen asks for a plain monitor rather than a
  smart TV, a direct HDMI cable, a wired keyboard with no wireless dongle,
  and no cameras in view. You can go back to the menu from it.
- **24 words, or 24 + 1.** The menu offers a 24-word seed on its own, or a
  24-word seed with a passphrase (the "25th word"), which is then required.

## Getting the watch-only kit off the device

After a new seed is verified, the Vault offers two ways to carry **public**
data to your online machine. Neither can move anything that spends.

- **USB stick.** Insert a FAT32 or exFAT stick when asked. The kit files are
  copied to a `holdfast-vault` folder, the stick is remounted read-only and
  compared, and you are told when it is safe to remove. Nothing on the stick
  is opened or run, and it is mounted with execution disabled. The Monero kit
  is copied only if you say yes, because it holds the private view key.
- **QR codes.** Each chain's screen offers QR codes for the first receive
  address and the watch-only descriptor of every address type, so nothing has
  to be plugged in at all.

A USB stick is still a device you are plugging into an air-gapped machine.
Use a new one or one you trust, and prefer QR codes if in doubt.

## What you need

- **A Raspberry Pi 3 Model B or B+, a Pi 4 Model B (any memory size), or a
  Pi 400.** One image boots all of them; the system uses well under 1 GB.
  Other models (Pi 5, Zero 2 W, Compute Modules) will not boot this image.
- **A microSD card of 1 GB or more.** The image is 256 MB and is only read,
  once, at power-on, so speed class and endurance rating do not matter. Use a
  name-brand card from a seller you trust (counterfeit cards are common),
  and keep it for this purpose only.
- A screen and HDMI cable (full-size HDMI on a Pi 3, micro-HDMI on a Pi 4), a
  wired USB keyboard, and the Pi's power supply (micro-USB on a Pi 3, USB-C
  on a Pi 4). Avoid wireless keyboards: their dongle is a radio.
- A six-sided die.
- Optional: a FAT32 or exFAT USB stick for the watch-only kit.

## Build

Needs a Linux machine with the usual build tools (`build-essential bc cpio
rsync unzip file wget curl xz-utils libssl-dev`) and about 15 GB of disk.

```sh
os/build.sh rpi      # -> os/output/rpi/images/holdfast-vault-rpi.img
os/build.sh qemu     # -> os/output/qemu/images/Image (emulator test build)
python3 os/test/qemu-boot.py os/output/qemu/images/Image
```

CI (`.github/workflows/os-image.yml`) runs both builds, boot-tests the
emulator build, and uploads the Pi image as the `holdfast-vault-rpi`
artifact with its SHA-256.

## Flash and boot

1. Check the download: `sha256sum -c holdfast-vault-rpi.img.xz.sha256`
2. Write it to a microSD card with Raspberry Pi Imager ("Use custom"),
   balenaEtcher, or `xz -dc holdfast-vault-rpi.img.xz | sudo dd of=/dev/sdX bs=4M conv=fsync`.
3. Connect an HDMI screen (on a Pi 4, the port nearest the power socket) and
   a USB keyboard. Leave Ethernet unplugged. Power on.

## First-boot hardware checklist

These are the things an emulator cannot prove. Please record each result.
Results so far are from a Raspberry Pi 3 B+ on 2026-11-26 (image built from
f4456a3); a second pass on the image from 7bc4506 is pending.

- [x] The HoldFast menu appears on HDMI within about 30 seconds.
- [x] The USB keyboard works in the menu (on a Pi 4, try both blue and black
      USB ports).
- [x] Menu option 5 (self-test) reports all checks passed (38 checks).
- [ ] Option 1 shows "No active network interfaces", with an Ethernet cable
      plugged into a live router. (Shown with no cable; not yet with one.)
- [ ] A phone's Wi-Fi and Bluetooth scans show no new device near the Pi.
- [ ] The ceremony completes, and option 3 (recovery drill) reproduces the
      same fingerprint. (Ceremony completed; drill not yet run.)
- [ ] Pull the card after the menu appears: the device keeps working.
- [ ] A phone camera reads a QR code from the screen and the text matches.
      (Codes draw cleanly on HDMI; not yet scanned.)
- [ ] The kit saves to a real USB stick and the files open on another machine.
      (First stick was an installer and was rightly refused.)
- [x] After power-off, the card's contents are unchanged (same SHA-256 when
      read back on another machine).

Found on the first pass and fixed in 7bc4506: dice typed one per line were
judged one line at a time, patterned "dice" such as 654321... were accepted,
the console font drew dashes, ellipses and check marks as boxes, and the USB
error did not say what was on the stick.

## Layout

```
os/build.sh                         pinned Buildroot fetch + build
os/configs/                         holdfast_rpi_defconfig, holdfast_qemu_defconfig
os/board/holdfast/                  kernel fragments, boot files, session menu, USB export
os/package/holdfast-node/           official Node.js binary, pinned by hash
os/package/holdfast-vault/          the tool bundle from dist/
os/test/qemu-boot.py                serial-console boot test
```

## Not done yet

- QR codes draw on a real HDMI screen but have not yet been scanned with a
  phone, and USB export has only succeeded against an emulated stick.
- Image builds are **not** yet reproducible: the same commit (92fcd17) built
  on GitHub Actions and on another machine gave different raw image hashes.
  Compare raw `.img` hashes only; `.xz` output differs between machines.
- A kernel without loadable-module support at all, and a build for a board
  with no radio chip (Pi 2B), are planned hardening steps.
- Node.js is the official prebuilt binary, not compiled from source.
