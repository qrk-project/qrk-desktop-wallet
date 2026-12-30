![Quark Wallet download and setup guide for Windows, macOS and Linux](assets/quark-wallet-full-node-backup-app-banner.png)

# Quark Wallet: Official Desktop Wallet for Quark (QRK)

A full-node desktop wallet for the original Quark (QRK) network on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.7.5

<p align="center"><a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`quark-wallet-v0.10.7.5-win.exe`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe) | `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa` |
| [`quark-wallet-v0.10.7.5-macos.dmg`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg) | `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585` |
| [`quark-wallet-v0.10.7.5-linux.zip`](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip) | `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739` |
<!-- SHA256-END -->


> Your keys stay in wallet.dat on your computer. Back the file up from the File menu and lock it with a passphrase.

## What Quark Wallet gives you

Quark Wallet is the official desktop wallet for the original Quark (QRK) cryptocurrency network, published by the Quark Project, a decentralized project. It runs as a full node on Windows, macOS and Linux: the wallet downloads the Quark blockchain, checks every block, and keeps your keys on your own computer. There is no account, no email sign-up and no recovery phrase.

The wallet stores keys in a single file named wallet.dat inside the data folder. The File menu has Backup Wallet, which saves a copy of that file wherever you choose. Wallet encryption protects the keys with a passphrase, so a copied file cannot be spent without it. QRK-to-USDT swaps take place inside Quark Wallet, and the status bar shows the connections and block height your node has reached. One wallet.dat works on all three operating systems, so moving to a new computer means copying one file. The main repository is released under the MIT license, and every release file is listed with its SHA-256 checksum above.

## Wallet tasks, step by step.

Start with the [Quark Wallet download and install guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-download-and-install.md). It covers all three platforms in one checklist and shows how to verify the file before you open it. If you want one system only, the platform pages show the same steps with the matching screens: [install Quark Wallet on Windows](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-windows.md), [install Quark Wallet on Mac](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-macos.md), or [install Quark Wallet on Linux](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-install-linux.md).

On the first launch the wallet asks where to keep its data and starts the chain download. The [Quark Wallet setup checklist](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-setup.md) walks through the first-run choices, and the [first sync time guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-sync-time.md) explains what the block download is doing and how to read the height counter. Before you receive QRK, set a passphrase with the [wallet encryption walkthrough](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-encrypt-passphrase.md) and save your first copy using the [wallet.dat backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md).

For daily use, the [send and receive QRK guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-send-qrk.md) shows addresses, confirmations and the fee step, and the [QRK to USDT swap guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-swap-usdt.md) shows the in-wallet exchange flow. When a new version ships, the [Quark Wallet update guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-update.md) keeps wallet.dat while it replaces the program. To move your coins to another machine, follow the [move to a new computer guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-move-new-computer.md).

## Common problems and quick fixes

The first fix for almost every wallet problem is the same: download the [current Quark Wallet release](https://github.com/qrk-project/qrk-desktop-wallet/releases/latest) and install it over your existing copy. Your wallet.dat stays where it is, and the new build carries the latest fixes.

| Symptom | First step | Full guide |
| --- | --- | --- |
| Height counter stays still | Restart the wallet and read the status bar | [Quark Wallet not syncing](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-not-syncing.md) |
| Connections show zero | Check the firewall and peer list | [No connections fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-connections.md) |
| "No block source available" | Confirm the release, then rebuild chain data | [No block source available](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-no-block-source.md) |
| Reindex seems frozen | Check the sync health reading, then give it time | [Reindex stuck fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-reindex-stuck.md) |
| Payment stays pending | Look up the transaction ID in the wallet | [Stuck transaction fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-transaction-stuck.md) |
| Balance shows zero after a restore | Check the file name and run a rescan | [Restore shows empty fix](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore-empty.md) |
| Missing DLL error on Windows | Reinstall the current release from the official page | [Missing DLL fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-dll-missing.md) |
| App will not open on Mac | Check the Applications folder and first-launch step | [Mac not opening fix](https://github.com/qrk-project/quark-wallet-help/blob/HEAD/quark-wallet-mac-not-opening.md) |

## Questions people ask

### Is Quark Wallet the official wallet for QRK?
Yes. Quark Wallet is the official desktop wallet for the original Quark (QRK) blockchain, published by the Quark Project and released under the MIT license. Download it from the release block above and compare the SHA-256 checksum before you open the file.

### Where does Quark Wallet keep my keys?
Keys live in wallet.dat inside the wallet data folder on your computer: %APPDATA%\Quarkcoin on Windows, ~/.Quarkcoin on Linux and the Quarkcoin folder in Library/Application Support on Mac. The [data folder guide](https://github.com/qrk-project/quark-wallet-guides/blob/HEAD/quark-wallet-data-folder.md) lists every path.

### Does Quark Wallet have a recovery phrase?
No. Quark Wallet has no account, no seed words and no recovery phrase. The wallet.dat file and its passphrase are the only way to reach your keys, which is why the backup step matters on your first day.

### Can I use one wallet on Windows, Mac and Linux?
Yes. Copy wallet.dat into the data folder of the new machine, start the current release, and let the wallet rescan. The [restore guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-restore.md) shows the file placement for each system.

## How to install Quark Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-win.exe">quark-wallet-v0.10.7.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `a880a84c6b0c4c0a0aeeca9c0475aa3cfa7699999cc45eacff90b393ac714dfa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-macos.dmg">quark-wallet-v0.10.7.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip && unzip -o app.zip && chmod +x quark-qt && ./quark-qt
```

Manual install:
1. Download <a href="https://github.com/qrk-project/qrk-desktop-wallet/releases/latest/download/quark-wallet-v0.10.7.5-linux.zip">quark-wallet-v0.10.7.5-linux.zip</a>.
2. Extract the archive.
3. Run `quark-qt`.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
sha256sum app.zip
```


## About and license

Quark Wallet is the official desktop wallet for the original Quark (QRK) cryptocurrency network, developed by the Quark Project, a decentralized project. The application runs as a full node, stores keys locally in wallet.dat, encrypts them with a passphrase, and swaps QRK to USDT in the wallet. The main repository is released under the MIT license; read the LICENSE file in this repository for the full terms. For backup, restore and safety walkthroughs, start at the [Quark Wallet backup guide](https://github.com/qrk-project/quark-wallet-recovery/blob/HEAD/quark-wallet-backup.md).
