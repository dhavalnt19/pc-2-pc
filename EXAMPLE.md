# 🧭 Example: PC1 runs the relay, PC2 connects to PC1

This example shows the setup where **PC1 runs the relay and also chats**, and **PC2 connects to PC1 over the network**.

| | PC1 (relay PC) | PC2 (other PC) |
|---|---|---|
| Role | Runs the relay **and** a chat | Runs a chat only |
| IP address | `192.168.0.103` (example, use yours) | `192.168.0.110` (example) |
| Relay address it types | `127.0.0.1` (= "this same PC") | `192.168.0.103` (= PC1's IP) |
| Port | `9001` | `9001` (same) |
| Key at the end of the chat command | **PC2's** public key | **PC1's** public key |

> 💡 **Why `127.0.0.1` on PC1?** The relay runs on PC1 itself, and `127.0.0.1` always means "this same computer".
> PC2 is a different computer, so it must use PC1's real network IP instead.
> (PC1 could also use its own IP `192.168.0.103`; both work.)
>
> 🔑 **The key at the end is always the OTHER person's public key**, never your own.

---

## Step 1: Find PC1's IP address (needed by PC2)

| PC1 platform | Command |
|---|---|
| 🪟 Windows | `ipconfig` → read **IPv4 Address** |
| 🍎 macOS | `ipconfig getifaddr en0` (try `en1` if empty) |
| 🐧 Linux | `hostname -I` |

Both PCs must be on the same Wi-Fi/router. Example result: `192.168.0.103`.

## Step 2: Create a key on each PC (once)

**On PC1:**
```
.\start.bat keygen
```
**On PC2:**
```
.\start.bat keygen
```
Each prints a 64-character public key. Call them `KEY_PC1` and `KEY_PC2`.
(If it says "Identity already exists", run `.\start.bat pubkey` to show the key again.)

## Step 3: Swap keys

Send `KEY_PC1` to PC2 and `KEY_PC2` to PC1 (copy and paste in a message). Public keys are not secret.

## Step 4: PC1, start the relay (window 1)

```
.\start.bat relay 9001
```
You should see `Relay listening on :9001`. **Leave this window open.**
If Windows Firewall asks, click **Allow**.

## Step 5: PC1, start its chat (open a NEW window 2)

Use `127.0.0.1`, the port, and **PC2's key**:
```
.\start.bat chat 127.0.0.1 9001 KEY_PC2
```
You should see `[connected to relay, waiting for peer...]`.

## Step 6: PC2, connect to PC1

Use **PC1's IP**, the same port, and **PC1's key**:
```
.\start.bat chat 192.168.0.103 9001 KEY_PC1
```

## ✅ Result

Both screens show:
```
[connected to relay, waiting for peer...]
[peer joined - verifying identity...]
[peer authenticated - secure session established, you can type now]
you> hello!
```
Type a message and press **Enter**. Press **Ctrl+C** to quit.

---

## Summary of the 4 commands

```
PC1, window 1:  .\start.bat relay 9001
PC1, window 2:  .\start.bat chat 127.0.0.1      9001  <KEY of PC2>
PC2:            .\start.bat chat 192.168.0.103  9001  <KEY of PC1>
```

Mac/Linux: use `./start.sh` instead of `.\start.bat`. Replace the example IP and keys with your own, and don't type the `<` `>` brackets.

## Quick checks if it doesn't connect

| Problem | Fix |
|---|---|
| PC2 shows `cannot reach relay ... Connect call failed` | The relay isn't running on PC1, the IP is wrong, or PC1's firewall blocks port 9001. On PC2 run `Test-NetConnection 192.168.0.103 -Port 9001` (Windows) or `nc -vz 192.168.0.103 9001` (Mac/Linux). It must succeed. |
| Both show `waiting for peer...` forever | A key is wrong. PC1 must use PC2's key and PC2 must use PC1's key. Compare with `pubkey` on each PC. |
| `That is your own public key` | You pasted your own key. Use the other PC's. |
| `start.bat is not recognized` | In PowerShell type `.\start.bat` (with `.\`). |
| Firewall blocks the relay (PowerShell **as Administrator** on PC1) | `New-NetFirewallRule -DisplayName "pc-2-pc relay" -Direction Inbound -Protocol TCP -LocalPort 9001 -Action Allow` |
