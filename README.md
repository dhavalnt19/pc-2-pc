<div align="center">

# 🔐 pc-2-pc

**End-to-end encrypted terminal chat between two PCs. Mac · Linux · Windows, in any combination.**

![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)
![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)
![Encryption](https://img.shields.io/badge/crypto-X25519%20%2B%20ChaCha20--Poly1305-green)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow)

</div>

Each person has their own keypair. A small **relay** connects the two PCs but only ever sees
encrypted bytes. Both sides connect automatically, verify each other's identity, and chat in the terminal.

```mermaid
flowchart LR
    A["PC 1 (Windows / Mac / Linux)"] <-->|encrypted| R["Relay: forwards ciphertext only"]
    B["PC 2 (Windows / Mac / Linux)"] <-->|encrypted| R
```

## 📋 Contents

[Requirements](#-requirements) · [Setup (once)](#-setup-once) · [Start a chat](#-start-a-chat) · [Reconnect later](#-reconnect-later) · [Find your IP](#-find-the-relay-address) · [Troubleshooting](#-troubleshooting) · [Security](#-security-design) · [Tests](#-verify-it-yourself)

## ✅ Requirements

- [ ] **Python 3.8 or newer** on both PCs ([python.org](https://www.python.org/downloads/)). Windows: tick **"Add Python to PATH"** in the installer.
- [ ] **One machine to run the relay** that both PCs can reach (see [which address to use](#-find-the-relay-address)).
- [ ] This repo downloaded on both PCs: `git clone https://github.com/<your-username>/pc-2-pc.git` or download the ZIP.

Dependencies install **automatically** the first time you run the launcher.

---

## 🛠 Setup (once)

> Do this on **each** PC. Pick your platform:

<details>
<summary><b>🍎 macOS</b></summary>

Open **Terminal**, go to the project folder, then:

```bash
cd pc-2-pc
chmod +x start.sh        # only needed once
./start.sh keygen
```

It prints your **public key** (64 characters). Copy it and send it to your peer.
Python: install from python.org or `brew install python`.
If macOS asks *"Allow Python to accept incoming network connections?"* (relay machine only), click **Allow**.

</details>

<details>
<summary><b>🐧 Linux</b></summary>

```bash
cd pc-2-pc
chmod +x start.sh        # only needed once
./start.sh keygen
```

Debian/Ubuntu may need: `sudo apt install python3 python3-venv`.
It prints your **public key**. Copy it and send it to your peer.

</details>

<details>
<summary><b>🪟 Windows</b></summary>

Open the project folder, click the address bar, type `cmd` (or `powershell`) and press Enter.

```bat
start.bat keygen
```

> **PowerShell** needs a leading `.\` for every command: `.\start.bat keygen`.
> Don't double-click `start.bat`; run it from a terminal so you can see the output.

It prints your **public key**. Copy it and send it to your peer.

</details>

The first run takes ~20 seconds (it creates a private virtual environment and installs `cryptography`).
Your identity is saved permanently in `~/.pc2pc/identity`, so you only run `keygen` once.
Show your key again any time with `./start.sh pubkey` (Windows: `start.bat pubkey`).

### 🤝 Exchange public keys

Send your public key to your peer and get theirs, **over a channel you trust** (a call, in person, a message you can verify).
Public keys are not secret, but if you accept a wrong one you'd be talking to the wrong person.

---

## 💬 Start a chat

### Step 1: Start the relay (on ONE machine, keep it running)

<details>
<summary><b>🍎 macOS / 🐧 Linux</b></summary>

```bash
./start.sh relay 9000
```
</details>

<details>
<summary><b>🪟 Windows</b></summary>

```bat
start.bat relay 9000
```
Click **Allow** if Windows Firewall asks.
</details>

You should see `Relay listening on :9000`. **Leave that window open** and use a new window/tab for chatting.
The relay doesn't need any key.

### Step 2: Connect both PCs

Run this on **both** PCs. Use the **other person's** public key and the relay's address
(see [Find the relay address](#-find-the-relay-address)):

<details>
<summary><b>🍎 macOS / 🐧 Linux</b></summary>

```bash
./start.sh chat <relay_address> 9000 <peer_public_key>
```
</details>

<details>
<summary><b>🪟 Windows</b></summary>

```bat
start.bat chat <relay_address> 9000 <peer_public_key>
```
PowerShell: `.\start.bat chat <relay_address> 9000 <peer_public_key>`
</details>

Don't type the `<` `>` brackets. Example:

```
./start.sh chat 192.168.1.25 9000 74c34c1b03ea31fac90bf77f6fbfa68c1c2466e884f196ee1435b9b6b2ed570a
```

### Step 3: Wait for authentication, then type

```
[connected to relay, waiting for peer...]
[peer joined - verifying identity...]
[peer authenticated - secure session established, you can type now]
you> hello!
```

Type a message and press **Enter**. Press **Ctrl+C** to quit.
The app refuses to send anything until the peer is cryptographically verified.

> 💡 If the relay runs on the same PC as one of the chats, that PC uses `127.0.0.1` as the relay address.

---

## 🔄 Reconnect later

Your keys are saved, so there's **no setup** the next time. Just:

1. **Start the relay** again if it was stopped: `./start.sh relay 9000` (Windows: `start.bat relay 9000`).
2. **Run the same chat command** on both PCs (press ↑ in the terminal to recall it).
3. Wait for `[peer authenticated ...]`.

What reconnects by itself:

| Situation | What happens |
|---|---|
| Relay restarts or the network drops | Both clients retry every 3 seconds and re-establish the session with **new** encryption keys |
| Your peer closes and reopens the chat | You see `[peer disconnected]`, then it re-verifies when they return |
| The relay PC's IP address changed (home Wi-Fi often does this) | Find the new address and rerun the chat command with it |

---

## 🌐 Find the relay address

The address is where the **relay** runs, not necessarily your own PC.

| Where both PCs are | Run the relay on | Use this as `<relay_address>` |
|---|---|---|
| Same Wi-Fi / router | Either PC | That PC's **local IP** (below) |
| Different networks (Internet) | A **VPS** or any server with a public IP, TCP port 9000 open | The server's **public IP** |
| Different networks, no server | A PC at home with router **port forwarding** of TCP 9000 | Your **public IP** (many ISPs and mobile networks block this, a VPS is more reliable) |

**Find a PC's local IP**

| Platform | Command |
|---|---|
| 🍎 macOS | `ipconfig getifaddr en0` (Wi-Fi; try `en1` if empty) |
| 🐧 Linux | `hostname -I` |
| 🪟 Windows | `ipconfig`, then read **IPv4 Address** |

**Open the port on a Linux server:** `sudo ufw allow 9000/tcp`

**Test that the relay is reachable** (from the other PC):

| Platform | Command |
|---|---|
| 🍎 macOS / 🐧 Linux | `nc -vz <relay_address> 9000` |
| 🪟 Windows PowerShell | `Test-NetConnection <relay_address> -Port 9000` |

---

## 🧰 Troubleshooting

<details>
<summary><code>[cannot reach relay ... - Name or service not known]</code></summary>

The relay address is not a real address. Use an IP like `192.168.1.25`, not a placeholder word.
</details>

<details>
<summary><code>[cannot reach relay ... - Connect call failed]</code> / connection refused / timed out</summary>

The relay isn't running, the address is wrong, the PCs are on different networks, or a firewall blocks port 9000.
Start the relay, check the address, and run the reachability test above.
</details>

<details>
<summary>Connected, but stuck on <code>waiting for peer...</code></summary>

The other PC isn't connected yet, or one of you used the **wrong peer key**. Each PC must use the *other's* public key.
Run `pubkey` on each PC and compare with what your peer typed.
</details>

<details>
<summary><code>That is your own public key - use your peer's.</code></summary>

You pasted your own key. Use the key your peer sent you.
</details>

<details>
<summary><code>[!] dropped a message that failed authentication</code></summary>

Something sent data that didn't verify (tampering, or the wrong person in the room). It is ignored. If it keeps happening, re-check the peer key.
</details>

<details>
<summary><code>[no authenticated peer yet - message not sent]</code></summary>

You typed before the peer was verified. Wait for `[peer authenticated ...]`.
</details>

<details>
<summary><code>start.bat is not recognized</code> (Windows PowerShell)</summary>

Use `.\start.bat ...` with the leading `.\`.
</details>

<details>
<summary><code>Python 3.8+ not found</code></summary>

Install Python from python.org (Windows: tick **Add Python to PATH**), then open a **new** terminal.
</details>

<details>
<summary><code>Could not create venv</code> (Linux)</summary>

`sudo apt install python3-venv`
</details>

<details>
<summary><code>Permission denied</code> running <code>./start.sh</code></summary>

`chmod +x start.sh`
</details>

---

## 🔒 Security design

- **Identity:** an X25519 keypair per user, stored at `~/.pc2pc/identity` (permissions 600). Set `PC2PC_HOME` to use a different folder.
- **Mutual authentication:** each session combines four Diffie-Hellman results (Noise-KK style). Only the real holder of each private key can derive the session keys, so the relay or any outsider cannot impersonate either side.
- **Forward secrecy:** fresh ephemeral keys per connection, discarded after the handshake. Stealing a long-term key later does not reveal past conversations.
- **Messages:** ChaCha20-Poly1305 with a separate key per direction and strictly increasing counters (replay, reorder and reflection protection).
- **Relay:** pairs peers by a hash of the two public keys and sees only ciphertext.

### ⚠️ Limitations

- Verify your peer's public key through a trusted channel.
- Anyone who knows both public keys could occupy the room and block the chat (denial of service), but cannot read or forge messages.
- The relay can see IP addresses, timing and message sizes, not content.
- The private key file is not password-protected; protect your account and disk.
- Messages sent while the peer is offline are not delivered. Max 2 peers per room.

## 🧪 Verify it yourself

```bash
python3 test.py        # Windows: python test.py
```

Checks replay, tampering, reflection, forward secrecy, impostors and invalid keys, and runs real
client/relay processes including a relay restart and an attacker injecting junk.
Tested on Linux, macOS and Windows.

## 📁 Files

| File | Purpose |
|---|---|
| `chat.py` | The chat client (keygen, pubkey, chat) |
| `relay.py` | The relay server (standard library only) |
| `start.sh` / `start.bat` | Launchers that set up Python automatically (Mac/Linux, Windows) |
| `test.py` | Self-test |
| `requirements.txt` | Dependency list (`cryptography`) |

## 📄 License

MIT
