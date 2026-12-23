![Argentum integration and staging tree](assets/argentum-wallet-desktop-client-app-banner.png)

# Argentum integration and staging tree

The integration and staging source tree for the Argentum (ARG) proof-of-work network. The downloads below are the companion Argentum Wallet desktop app.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


## What this repository does

This repository holds the Argentum integration and staging tree. It is the network-side source tree for Argentum (ARG), the proof-of-work cryptocurrency that launched in June 2013 and has produced blocks continuously since then. The tree is where network changes are integrated and staged before they reach a release, and it is the reference for how the chain itself is defined: its consensus rules, its six proof-of-work algorithms and its 45-second block target.

If you are looking for the wallet you install on a computer, the downloads at the top of this page are the companion Argentum Wallet desktop app, and the client source lives in the [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) repository. This repository is the other side of the project: the network source that the wallet has to agree with.

The default branch is `3.11.4.1`, and the project is released under the MIT license. Six proof-of-work algorithms share the chain (Scrypt, SHA-256d, Lyra2REv2, Myriad-Groestl, Argon2d and Yescrypt), each with its own difficulty, and any of them can find the next block. Difficulty retargets across six slots, which keeps a 45-second target block time. The integration tree is where the code that implements those rules lives and changes.

The Argentum name is used in several other fields, including the metal silver and unrelated products, and none of those are connected to this network. The ticker ARG identifies the cryptocurrency on this chain, which has mined blocks since June 2013 and is not a token issued on another chain. The integration tree belongs to that coin and to no other product.

## Who uses it

Node operators, miners, developers and reviewers use this tree. A miner needs the consensus rules of the network to know what a valid block looks like. A node operator building a node from source needs the same code the wallet validates against. A developer who wants to test a change to the network rules works in the staging tree first, then checks that a desktop client in the argentum-wallet repository agrees with the result.

Wallet users also benefit from it indirectly. Every balance the Argentum Wallet desktop client shows comes from blocks it validated against these rules, and the six-algorithm difficulty schedule that sets the block pace is defined here. When a support question asks why blocks slowed down or why a client on an older chain looks stuck, the answer lives in this tree.

The Edge wallet repositories on the same account are separate codebases and are not part of this tree. The [edge-react-gui](https://github.com/argentumcoin/edge-react-gui) repository holds Edge Wallet mobile application source, and [edge-currency-bitcoin](https://github.com/argentumcoin/edge-currency-bitcoin) holds the Edge Bitcoin currency plugin.

## Setup

The tree is a standard source checkout. Start by installing Git, then clone the default branch:

```bash
git clone -b 3.11.4.1 https://github.com/argentumcoin/argentum
```

From there, read the README in the repository for the branch you checked out. It lists the compiler, the build dependencies and the configure steps for that exact branch, and those details change between branches. Build on a machine you control, keep the chain data on a disk with room for growth, and keep a backup of any wallet file the node creates.

If you only need to hold, send and receive ARG, you do not need this tree at all. Install the companion desktop wallet from the download block on this page. The [setup guides](https://github.com/argentumcoin/argentum-wallet-setup) cover the install prompts for Windows, macOS and Linux, and the [sync guides](https://github.com/argentumcoin/argentum-wallet-sync) explain how the node in the wallet finds peers and follows the tip.

## Contents

The repository contains the integration and staging source on the default branch `3.11.4.1`, the project README that the repository itself carries, and the MIT license file that governs reuse. The branch list in the repository shows the working branches used for integration and staging, and each branch carries its own build notes.

On the account side, the related repositories are [argentum-wallet](https://github.com/argentumcoin/argentum-wallet) for the desktop client and its release packages, [argentum-wallet-setup](https://github.com/argentumcoin/argentum-wallet-setup) for installation guides, [argentum-wallet-sync](https://github.com/argentumcoin/argentum-wallet-sync) for peers and block height, [argentum-wallet-backup](https://github.com/argentumcoin/argentum-wallet-backup) for wallet.dat backups, and the two Edge wallet repositories described above.

## Documentation and license

Start with the README in the branch you check out. For the wallet side of the project, the account publishes a set of guides that cover the client in plain steps: the [Argentum Wallet guides](https://github.com/argentumcoin/argentum-wallet-setup) cover installation, the [sync guides](https://github.com/argentumcoin/argentum-wallet-sync) cover peers and height, and the [backup guides](https://github.com/argentumcoin/argentum-wallet-backup) cover wallet.dat and key safety.

Factual questions about the coin are answered in the article [Argentum Coin (ARG): Proof-of-Work Chain Since 2013](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-coin-arg.md), which also covers the six algorithms and the retarget window.

This repository is released under the MIT license. Read the LICENSE file in the repository for the full terms, including the permission to use, copy, modify and distribute the software.

The project is the official Argentum (ARG) work on the argentumcoin account. Every download for the desktop client carries a published SHA-256 checksum on the release page, and the release page is the only place to get a package that the project published.
