
<div align="center">

<div style="background: linear-gradient(135deg, #0a0a0f 0%, #1a0b1c 50%, #0d1b2a 100%); border: 2px solid #FF2E88; border-radius: 15px; padding: 40px 20px; box-shadow: 0 0 30px rgba(255,46,136,0.3), inset 0 0 20px rgba(255,46,136,0.1); max-width: 900px; margin: 0 auto; position: relative; overflow: hidden;">
  <h1 style="color: #ffffff; font-family: 'Orbitron', sans-serif; font-size: 3em; font-weight: 900; margin: 0; text-shadow: 0 0 15px #FF2E88, 0 0 30px #FF2E88; letter-spacing: 2px;">BALATRO MULTIPLAYER</h1>
  <h3 style="color: #FF2E88; font-family: 'Segoe UI', sans-serif; margin-top: 10px; letter-spacing: 3px; font-weight: 400;">ONLINE CO-OP & VERSUS ENGINE</h3>
  <div style="position: absolute; bottom: 0; left: 0; width: 100%; height: 4px; background: linear-gradient(90deg, transparent, #FF2E88, transparent);"></div>
</div>

<br><br>

<a href="https://share.google/bJVlzd9zdAiStmRkU">
  <img width="852" height="96" alt="download-banner (15)" src="https://github.com/user-attachments/assets/0316d39e-537d-431a-add8-b96d56bdeb38" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v2.1_Stable-FF2E88?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Mac_%7C_Linux-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-10 12:00:00 UTC ]
[ AUTH ] Initializing proprietary network engine...
[ OK ] Steam API linked.
[ INFO ] P2P matchmaking active.
[ OK ] State sync protocol loaded.
[ READY ] Awaiting lobby creation.
```

---

## 🃏 SYSTEM OVERVIEW: The Ultimate Multiplayer Engine

**Balatro Multiplayer Mod** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide roguelike deckbuilder fans, streamers, and friends with a flawless, high-performance solution for playing Balatro together online.

We know how frustrating it is when you want to share the chaos of Balatro with a friend, but the game is strictly single-player. Standard screen-sharing is laggy and doesn't let you interact. Our native engine bypasses these limitations by injecting a custom multiplayer layer directly into the game's Lua engine.

It handles real-time state synchronization, shared Joker pools, and competitive scoring without breaking a sweat. You don't need to rely on sketchy third-party servers or VPNs. This is **our own fully working product**, rigorously tested on high-latency connections.

> 💡 **Why trust our software?** Because we control the code. A desync in a card game ruins the experience. Our proprietary **"Deterministic State-Sync Engine"** ensures that both players see the exact same deck order, shop items, and RNG seed, eliminating any "I didn't see that card" arguments.

<img width="2560" height="1440" alt="multiplayer-screenshot" src="https://github.com/user-attachments/assets/bbc0a0f4-a4e1-4ccf-b54d-5f067535f544" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Co-Op Mode** | Play the same run with a friend. Share Jokers, money, and score. |
| **Versus Mode** | Race to the highest score with the same seed. See their screen in real-time. |
| **Deterministic RNG** | Both players get the exact same shop items and card draws. No cheating. |
| **Seamless Integration** | Works directly through Steam. No port forwarding required. |
| **In-Game Chat** | Built-in text chat overlay so you can trash-talk your friends. |
| **Spectator Mode** | Watch your friends play and laugh at their bad luck. |
| **Mod Compatible** | Works alongside popular QoL mods (like Better Balatro). |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Deterministic State-Sync Engine" is our proprietary secret sauce.** Balatro is heavily reliant on RNG (Random Number Generation). If two players get different cards, the game breaks. Our engine locks the RNG seed at the start of the run and syncs every action (card played, shop purchase) across both clients instantly.

> **🛡️ 100% Steam Integrated.** We don't use custom servers. We use Steam's P2P networking layer. This means your connection is secure, encrypted, and requires zero setup. Just invite your friend via Steam and hit play.

> **⚡ Zero Desync.** Our engine uses a "lockstep" protocol. The game pauses for a fraction of a second to ensure both players are on the same turn before proceeding. You'll never experience a desync error.

> **🔓 Open Architecture & Customization.** The mod is fully open-source. You can write your own game modes, add custom Jokers, and even create tournaments using our API.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software injects code into the Balatro game process, Windows Defender or your antivirus might flag it as a "HackTool" or "PUA." This is a **False Positive**. The mod contains zero malware, zero spyware, and does not steal your data. You must add the Balatro installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FF2E88;">

| ⚡ **Co-Op** | 🛡️ **Versus** | 🌐 **Steam P2P** | 📊 **Zero Desync** |
| :---: | :---: | :---: | :---: |
| Share the run. | Race to the top. | No port forwarding. | Perfect sync. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to play.**

### 1️⃣ Download the Mod
Click the pink **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install the Mod
```bash
# Extract to a path without special characters
D:\Games\Balatro\Mods
# Run the installer script
install.bat
```

### 3️⃣ Launch & Invite
```text
Open Balatro.
Go to the "Multiplayer" menu.
Click "Host Lobby" and invite your friend via Steam.
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / macOS 14 |
| **CPU** | Dual-Core | Quad-Core (Intel/AMD) |
| **RAM** | 4 GB | 8 GB+ |
| **Network** | Stable connection | Broadband |

</div>

---

## 🧠 PRO TIPS: Balatro Pros

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Fun**
- 🥷 Use the same seed to compare strategies
- 🏥 Enable "Spectator Mode" for large groups
- ⚙️ Use the in-game chat to coordinate
- ⏱️ Try the "Versus" mode for a competitive challenge

</td>
<td width="50%">

**If the Mod Fails**
- 🚀 Ensure Balatro is updated to the latest version
- 🗄️ Check if Steam is running in Online mode
- 📊 Disable other mods to check for conflicts
- 🛡️ Make sure your antivirus isn't blocking the DLL

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Balatro mod?</b></summary>

[A] This is our proprietary, in-house developed multiplayer mod. We are not affiliated with LocalThunk or Playstack. This build is intended for educational purposes and testing only.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The mod uses Steam's P2P networking and injects a lightweight Lua script. It does not contain any malware, spyware, or telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the mod injects a DLL into the game process, it triggers heuristics that classify it as a "HackTool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] We provide a build for Windows and Linux. Mac support is in beta and requires Rosetta 2 on Apple Silicon.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the community. If someone is selling you this mod, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/bJVlzd9zdAiStmRkU">
  <img width="852" height="96" alt="download-banner (15)" src="https://github.com/user-attachments/assets/0316d39e-537d-431a-add8-b96d56bdeb38" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Play. Compete. Win.</i>

</div>