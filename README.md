![DynexSolve reference DNX miner](assets/dynex-wallet-desktop-dnx-self-custody-app-banner.png)

# DynexSolve

Reference implementation of the DynexSolve DNX miner for CUDA hardware. The downloads below are the companion Dynex Wallet desktop app.

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.2.3

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dynex-wallet-windows-v2.2.3.exe`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dynex-wallet-macos-v2.2.3.dmg`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dynex-wallet-linux-x64-v2.2.3.zip`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip) |


## What this repository does

DynexSolve is the miner at the centre of the Dynex network, and this repository is its reference implementation, published at version 2.2.5. It holds the part of the miner that solves the DynexSolve chip algorithm on an NVIDIA GPU through CUDA, together with the mining loop that receives work, solves it and submits a result. Reading it is the clearest way to understand what proof-of-useful-work means in practice: the work a miner receives is a problem, the result that counts is a solution, and the chain rewards the machine that returned a valid one.

The published code is deliberately incomplete. The Stratum communication handler and the Mallob job-scheduling handler are redacted, because those two pieces are what let a client talk to a live pool and to the network scheduler. What remains is the algorithm and the mining logic, which is what the repository is meant to teach. That redaction is also why the tree cannot be compiled into a working pool miner as it stands, and why the repository describes itself as reference material rather than a production miner.

Performance follows from the same decision. The reference implementation is the straightforward version of the algorithm, not the optimised one, so its hash rate sits below the commercial miners that miners actually run. If the goal is DNX income, use a production miner; if the goal is to understand the algorithm, or to check what a pool is asking your machine to do, this is the readable copy.

## Who uses it

Developers studying the DynexSolve algorithm start here, because the mining loop and the CUDA path are both visible and small enough to follow. Miners who want to know why a pool sets a payout threshold, or what a Mallob Network ID is, find the answer in the same code that a pool operator reads when they check compatibility. Pool operators use it as the reference for the work format their Stratum layer must produce.

It is a poor fit for anyone who simply wants to mine. Commercial miners outperform it by design, and the missing handlers mean a fresh clone cannot join a pool without work that this repository does not provide. The honest use is study, comparison and troubleshooting, not production hashing.

## Why the miner solves problems

Most proof-of-work mining spends electricity on a hash puzzle whose answer nobody keeps. DynexSolve instead receives a problem from the network and returns a solved instance, which is why the work is called proof-of-useful-work: the same GPU time that secures the chain also produces a result somebody wanted. The scheduling layer decides which problems go to which machine, and the miner solves what it is given.

That difference explains both the shape of this code and why a pool asks about your graphics card rather than only your hash rate. The solve path is the part of mining that varies by hardware, and the CUDA kernels here are the reference version of it.

## Setup

Building anything from this tree needs a CUDA toolkit and a C++ compiler that matches it, because the algorithm runs on the GPU. Beyond that, expect the build to stop at the missing handlers: a clone of this repository does not contain the code that connects to a pool, so a link step that expects it will fail. That failure is the intended state of the published code, not a broken checkout.

To mine DNX today, download a pre-compiled miner instead. The official releases of the wallet repository include DynexSolve builds for the supported operating systems, and the [release page](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest) is where those files live. Point the miner at your pool with the command line your pool operator publishes, and give it a wallet address you control.

On first run the miner is assigned a Mallob Network ID, a short identifier the network uses to schedule jobs to your machine. Keep it: pool operators ask for it when they help with a configuration problem, and it is the quickest way to tell one rig from another in a log.

## Contents

- The miner source for the DynexSolve algorithm, including the CUDA kernels that do the solving.
- The mining loop that receives work, runs the solve and reports a result.
- The version marker for the 2.2.5 reference release.
- Placeholders where the Stratum and Mallob communication handlers are withheld.

## Documentation and license

Payout behaviour is documented in the guides: the [pool payout threshold guide](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynex-pool-payout-threshold.md) explains why pools batch payments, and the [mining income guide](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/track-dnx-mining-income.md) shows how to follow what arrives. Coins you mine belong in the desktop wallet published in the [main repository](https://github.com/Dynex-project/Dynex-Desktop-Wallet). This repository ships without a LICENSE file, so treat the code as reference material and confirm terms with the publisher before reuse.
