# Design note: offline signing on the Vault

Status: proposal, no code yet. Nothing here changes how addresses are made
today.

Decided (Dec 18): the Vault is **stateless**. It retains nothing between
sessions; the words are entered again every time it signs. See
[Stateless by design](#stateless-by-design).

## The problem

The Vault makes addresses whose keys have never been near a network. That
guarantee lasts only until the first spend. Today the README says spending
"means restoring the seed in an offline signing wallet", and in practice the
easiest offline wallet to reach for is a phone. The moment the 24 words are
typed into a phone, the air gap is gone and the coins are only as safe as that
phone.

The fix is to keep signing on the Vault too. The online side builds the
transaction, the Vault checks and signs it without ever going online, and only
the signed transaction comes back out. Keys never leave the Pi; the only thing
that crosses the gap is data that is public once broadcast anyway.

## The flow

```
 ONLINE (watch-only)                      OFFLINE (Vault Pi)
 ───────────────────                      ──────────────────
 1. Pick recipient + amount
 2. Build unsigned PSBT  ── QR / microSD ──▶ 3. Parse and check the PSBT
                                             4. Show amount, fee, destination
                                                and change on the Pi's own screen
                                             5. Owner confirms with Pi's buttons
                                             6. Sign (keys from seed, in RAM)
 8. Check, then broadcast ◀── QR / microSD ── 7. Output signed tx
```

1. **Watch-only wallet.** The watch-only kit this tool already writes
   (master fingerprint, account xpubs, BIP380 descriptors) is exactly what a
   coordinator needs. DigiByte Core can do this today with the
   `importdescriptors` step in the README, then `walletcreatefundedpsbt`.
   HoldFast Mobile can follow once it has watch-only support (compact block
   filters, on the roadmap).
2. **Unsigned PSBT** (BIP174). Each input carries its derivation path and the
   master fingerprint, so the Vault knows which key signs it without guessing.
3. **Parse and check** on the Pi. Reject anything malformed, anything with a
   fingerprint that is not this seed's, and any sighash other than `ALL`.
4. **Show it on the Pi's screen,** not the phone's. The phone is the device
   we are assuming may be compromised, so its screen proves nothing. Show:
   each destination address in full (split into groups of 4 for reading),
   the amount, the fee as an absolute amount and as a rate, the change
   amount marked as change, and locktime or RBF if set.
5. **Confirm on the Pi.** A physical button press, not a timeout.
6. **Sign.** The owner enters the words (and passphrase, if one is used).
   Keys are derived in RAM for this signing only, and everything is gone at
   power-off. See [Stateless by design](#stateless-by-design).
7. **Output** the finalized raw transaction (smaller than a signed PSBT), or
   the signed PSBT if the coordinator wants to finalize it.
8. **Broadcast** from the online side, after it checks the signed tx spends
   the same inputs and pays the same outputs it asked for.

## Stateless by design

The Vault keeps no seed, no PIN, no wallet file and no settings between
sessions. Each signing session is one-time:

1. Boot from a read-only image.
2. Enter the 24 words, plus the passphrase if the seed uses one.
3. The Vault derives the master fingerprint and refuses to go on unless it
   matches the fingerprint in the PSBT.
4. Check, confirm, sign, output (steps 3 to 7 above).
5. Power off. RAM is the only place the seed ever lived.

What this buys: there is nothing on the device or its card to steal, copy or
brute-force, and a lost or seized Vault gives away nothing. It also matches
the cold-prep ceremony today, which never writes a secret to disk.

What it costs, and how to soften it:

- **Typing 24 words every spend** is slow and puts the words on screen each
  time. Sign in a private place, clear the screen as soon as the words are
  checked, and batch spends where possible. A SeedQR scan (the SeedSigner
  approach) makes entry fast if the Vault gets a camera, but that QR is then
  a full backup of the seed and must be guarded like the words.
- **Typos.** The BIP39 checksum catches most mistyped words. A mistyped
  passphrase does not: it silently gives a different, valid wallet. The
  fingerprint check in step 3 is what catches it, so it is not optional.
- **Dice and passphrase.** Dice are only for making a seed; signing needs no
  dice. The passphrase is never stored, so it is typed with the words every
  time, hidden, and never shown back.
- **Nothing persists on the SD card.** The boot card is mounted read-only. If
  microSD is used to move transactions, that card carries only the unsigned
  PSBT in and the signed transaction out. No logs, no swap, no history; any
  scratch files live in RAM (tmpfs).
- **No saved preferences.** Anything the Vault would otherwise remember, such
  as a trusted address book or fee limits, either comes in with each session
  or is left out.

## Getting data in and out

| | Camera + QR | microSD |
|---|---|---|
| Hardware | Needs a Pi camera module and driver in the image | Already there |
| Direction | Optical, one way per hop, nothing writable crosses | The same card goes both ways and can carry anything |
| What can attack the Vault | The QR decoder | The filesystem driver, the card's own controller, any file on it |
| Exfiltration risk | Low: output is a QR the owner can see, low bandwidth | Higher: a compromised Vault could hide data on the card |
| Size | Needs animated QR for most PSBTs (below) | No practical limit, easy for Monero |
| Ease of use | Point and scan, no fiddly card swaps | Card in, card out, twice per spend |

Suggestion: support **QR as the main path** and **microSD as a fallback** for
large transactions. If microSD is used, mount it read-only and `noexec` for
input, accept exactly one file with a size cap, write exactly one output file,
then unmount. Never auto-run or auto-open anything on the card.

A **dedicated screen** matters more than the input choice. Step 4 only works if
the Pi has its own display the owner trusts.

### Animated QR (BC-UR)

A one-input PSBT fits in a single dense QR; two or three inputs usually do not.
Use the Blockchain Commons **Uniform Resources** format (UR type `psbt`,
older wallets use `crypto-psbt`) with its fountain-code multipart encoding:
the phone shows a looping sequence of QR frames and the Vault reassembles
them in any order, tolerating missed frames. It is what SeedSigner, Keystone,
Passport, Sparrow, Nunchuk and others already speak, which also makes the
Vault usable with existing coordinators.

## Per-coin notes

| Coin | Signing format | Notes |
|---|---|---|
| **DGB** | PSBT | DigiByte Core has the PSBT RPCs. Native SegWit (BIP84) and Taproot (BIP86) both work. Taproot signing needs the amount and script of *every* input (BIP341), so require `witness_utxo` on all inputs. |
| **BTC** | PSBT | The reference case. Same SegWit/Taproot rules as DGB. |
| **LTC** | PSBT | Ordinary outputs only. MWEB coins cannot be signed through a standard PSBT; refuse them with a clear message. |
| **DOGE** | PSBT (check coordinator support) | No SegWit, so every input needs its full previous transaction (`non_witness_utxo`) to prove its amount. Check which Dogecoin wallets can create PSBTs before promising this. |
| **XMR** | Monero's own files, not PSBT | Cold signing in `monero-wallet-cli` uses its own round trip: the view-only wallet exports outputs, the Vault imports them and exports **key images** back (without these the view-only wallet cannot see spends or the true balance), the view-only wallet makes `unsigned_monero_tx`, the Vault signs it into `signed_monero_tx`. Files are large, so microSD or animated UR (`xmr-output`, `xmr-keyimage`, `xmr-txunsigned`, `xmr-txsigned`, as used by Feather and Cake) is needed. |

Ship DGB first, then BTC/LTC, then DOGE, then Monero last since it has the
most moving parts.

## Defending against a swapped address or fee

The online side is assumed hostile. The things it might try, and what the
Vault does about each:

- **Swapped destination.** The full address is shown on the Pi. Since the
  Vault is stateless it cannot keep an address book; checking the address
  against a second, independent source (the recipient, a printed copy) is
  on the owner.
- **Fake change output.** Only label an output as change if the Vault itself
  derives that exact script from this seed, using the path in the PSBT, on
  this account's internal chain (`/1/*`), within a sane index range (for
  example below 1,000). Anything else is shown as an ordinary destination.
- **Lying about input amounts** to hide a huge fee. Require `witness_utxo`
  for every input on Taproot, and the full previous transaction
  (`non_witness_utxo`) for legacy and, ideally, SegWit v0 inputs, and check
  it hashes to the outpoint being spent. Warn loudly when the fee is above a
  set percentage or rate.
- **Wrong network.** Check each address's prefix (`dgb1`, `bc1`, `ltc1`, `D`,
  and so on) against the coin and network being signed; refuse testnet
  addresses in a mainnet spend.
- **Unusual sighash or scripts.** Refuse anything but `SIGHASH_ALL` on SegWit
  v0 and `SIGHASH_DEFAULT`/`ALL` on Taproot, and refuse input or output
  scripts the Vault does not recognise.
- **Signature as a covert channel.** A tampered Vault could leak key material
  through its signature nonces. Deterministic nonces make this checkable: the
  same PSBT signed by a second clean device must give the same signature.

## Libraries and crypto

No homemade crypto, same rule as the rest of the repo.

- **ECDSA** with RFC 6979 deterministic nonces. **Schnorr** per BIP340.
  BIP340 recommends mixing fresh randomness (`aux_rand`) into the nonce, which
  defends against fault and side-channel attacks but means signatures are no
  longer reproducible for the covert-channel check above. Pick one on purpose
  (open question).
- **PSBT handling:** `@scure/btc-signer` fits the JavaScript stack already
  pinned here (`@noble/curves`, `@scure/bip32`). `embit` (Python, used by
  SeedSigner and Specter) is the main alternative if the Pi side moves to
  Python.
- **QR decode:** a widely used, fuzzed decoder (zbar or zxing-cpp). The
  decoder is the Vault's main attack surface in the QR path, so keep it
  current and sandboxed.
- **BC-UR:** a Blockchain Commons reference implementation, not a rewrite.
- **Monero:** the official `monero-wallet-cli` in offline mode. Stateless
  means its wallet file is rebuilt from the seed each session, in RAM only,
  and the view-only wallet's outputs are imported again every time.
- Add PSBT signing test vectors (BIP174 and BIP371) to the self-test that
  already runs before every key is made.

## Prior art worth reading

- **SeedSigner:** Pi Zero, camera, stateless (seed scanned from a SeedQR
  each time), signs PSBTs over animated QR. The closest match to the Vault.
- **Coldcard:** microSD PSBT signing, strong change and fee checks.
- **Krux, Specter DIY, Passport:** other open designs for QR signing.

## Open questions for Mark

1. Camera, microSD, or both in the first version?
2. Which coordinator first: DigiByte Core, HoldFast Mobile watch-only, or
   both?
3. BIP340 nonces: deterministic (checkable by re-signing) or with `aux_rand`
   (BIP340's recommendation)?
4. Words only, or also SeedQR scanning if the Vault gets a camera?
5. Where does the multisig tier fit: same PSBT flow with the Vault as one
   cosigner, or later?
6. What screen and buttons does the Pi build have, and is the screen readable
   enough to check a full address?
