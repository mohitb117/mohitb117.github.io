---
layout: post
title: "Stop Re-Typing Wi-Fi ADB Ports: Auto-Discover Your Android Device with mDNS"
date: 2026-12-01
author: Mohit Bhalla
description: "When Android Studio drops Wireless Debugging after you lock your phone, use macOS Bonjour mDNS (_adb-tls-connect._tcp) to find your device's IP and random port in seconds."
tags: ["Android", "ADB", "macOS", "Developer Tools", "Productivity"]
image: /images/post-wifi-adb-mdns.jpg
permalink: /blog/wifi-adb-mdns-auto-discover/
---

If you use Android Wireless Debugging, you know the ritual: you lock your phone, grab coffee, come back to Android Studio, and your device has vanished from the target dropdown.

Worse, Android randomizes the Wireless Debugging port every time it restarts—so you end up unlocking your phone, digging into **Settings → Developer options → Wireless debugging**, reading a 5-digit port off a tiny screen, and typing `adb connect 192.168.x.x:xxxxx` all over again.

Here is the trick: **your phone is already broadcasting its current IP and random port over mDNS**. Even when `adb mdns services` returns nothing, macOS Bonjour can usually still see it.

## How mDNS + Bonjour Discovery Works End-to-End

When you enable Wireless Debugging on Android 11+, the phone's mDNS responder advertises its TLS endpoint on the local Wi-Fi multicast group (`224.0.0.251:5353`). On macOS, `mDNSResponder` (queried via `dns-sd`) caches those records even if ADB's own discovery daemon (`openscreen`) missed them:

```mermaid
sequenceDiagram
    autonumber
    participant Phone as Android Phone (adbd TLS + mDNS)
    participant Bonjour as macOS Bonjour (mDNSResponder / dns-sd)
    participant ADB as Mac Terminal / ADB (mTLS)

    Phone-->>Bonjour: Multicast _adb-tls-connect._tcp.local. (UDP 224.0.0.251:5353)
    ADB->>Bonjour: dns-sd -B _adb-tls-connect._tcp local.
    Bonjour-->>ADB: Instance name (e.g. adb-RFCX80FBB1X-A6BjoN)
    ADB->>Bonjour: dns-sd -L "<instance>" _adb-tls-connect._tcp local.
    Bonjour-->>ADB: Hostname + random port (Android_Z61SKBZC.local.:32975)
    ADB->>Bonjour: dns-sd -G v4 Android_Z61SKBZC.local
    Bonjour-->>ADB: IPv4 address (192.168.1.198)
    ADB->>Phone: adb connect 192.168.1.198:32975 (mTLS w/ paired RSA key)
    Phone-->>ADB: Connected!
```

## Step 1: Find Your Device on the Network

Browse for active Wireless Debugging services:

```bash
dns-sd -B _adb-tls-connect._tcp local.
```

You'll see an instance name like `adb-RFCX80FBB1X-A6BjoN`. Hit `Ctrl+C` once it appears.

## Step 2: Resolve Its Hostname and Current Port

Look up the instance to get its `.local.` hostname and whatever random port Android assigned this session:

```bash
dns-sd -L "adb-RFCX80FBB1X-A6BjoN" _adb-tls-connect._tcp local.
```

Output looks like:

```text
adb-RFCX80FBB1X-A6BjoN._adb-tls-connect._tcp.local. can be reached at Android_Z61SKBZC.local.:32975
```

Now resolve that `.local.` hostname to an IPv4 address (which avoids `.local` IPv6 link-local quirks in `adb`):

```bash
dns-sd -G v4 Android_Z61SKBZC.local
```

Then connect:

```bash
adb connect 192.168.1.198:32975
```

## The One-Liner Zsh Function (`adb-wifi`)

Drop this in your `~/.zshrc` so reconnecting takes one command and zero phone-unlocking (parameters are passed via `sys.argv` so untrusted mDNS strings are never interpolated into shell/Python code):

```bash
adb-wifi() {
  local instance host_port host port ip
  instance=$(python3 -c '
import subprocess, re
p = subprocess.Popen(["dns-sd", "-B", "_adb-tls-connect._tcp", "local."], stdout=subprocess.PIPE, text=True)
for line in p.stdout:
    m = re.search(r"_adb-tls-connect\._tcp\.\s+(\S+)", line)
    if m:
        print(m.group(1)); p.terminate(); break
')
  [ -z "$instance" ] && echo "No Wireless Debugging device found via mDNS." && return 1

  host_port=$(python3 -c '
import subprocess, re, sys
p = subprocess.Popen(["dns-sd", "-L", sys.argv[1], "_adb-tls-connect._tcp", "local."], stdout=subprocess.PIPE, text=True)
for line in p.stdout:
    m = re.search(r"can be reached at (\S+):(\d+)", line)
    if m:
        print(m.group(1).rstrip("."), m.group(2)); p.terminate(); break
' "$instance")
  host=${host_port% *}
  port=${host_port#* }

  ip=$(python3 -c '
import subprocess, re, sys
p = subprocess.Popen(["dns-sd", "-G", "v4", sys.argv[1]], stdout=subprocess.PIPE, text=True)
for line in p.stdout:
    m = re.search(r"(\d+\.\d+\.\d+\.\d+)", line)
    if m:
        print(m.group(1)); p.terminate(); break
' "$host")
  echo "Connecting to $ip:$port..."
  adb connect "$ip:$port"
}
```

Run `adb-wifi` whenever Android Studio loses sight of your phone—it discovers the current IP and port automatically.

## Security Considerations

Is auto-discovering ADB over mDNS safe? **Yes on trusted home/office networks, with a few important caveats on public Wi-Fi:**

1. **What mDNS exposes on the LAN:** Multicast DNS (`224.0.0.251:5353`) is unencrypted broadcast/multicast traffic. Anyone on the same Wi-Fi subnet can see your phone's advertised instance name (`adb-<serial>-<rand>`), device model, API level, and current port. Turn **Wireless debugging** off when you're on airport/coffee-shop Wi-Fi.
2. **Why `adb connect` is still protected:** Android 11+ Wireless Debugging (`_adb-tls-connect._tcp`) uses **mutual TLS (mTLS)** backed by the RSA keypair (`~/.android/adbkey`) you explicitly paired. Even if someone on the same network sees the port—or spoofs an mDNS record to point `adb connect` at their own machine—they cannot execute ADB commands without your paired private key.
3. **Avoid `adb tcpip 5555` on untrusted networks:** The legacy `adb tcpip 5555` fallback skips TLS pairing and leaves port `5555` listening on Wi-Fi until reboot. Keep that strictly for trusted private networks.
4. **Safe script handling:** Because mDNS hostnames and TXT records come from the network, always pass them as arguments (`sys.argv`) rather than interpolating them into shell commands.

## Bonus Tip

If `adb mdns services` is consistently blank on macOS, restart the ADB server using macOS's native Bonjour backend:

```bash
adb kill-server && ADB_MDNS_OPENSCREEN=0 adb start-server
```

---

> **How This Post Happened (Thank the AI Agents):** Full transparency—I didn't go looking up mDNS RFCs on a Tuesday night. I've been having a blast building side-project Android apps with AI coding agents over Wi-Fi ADB, and when my phone locked and dropped off Android Studio, I noticed the agent casually reconnecting to it anyway. Curious, I scrolled back through the agent's stream-of-consciousness logs, spotted it poking macOS Bonjour + `dns-sd` to sniff out `_adb-tls-connect._tcp`, and thought, *"Wait, that is way too cool to keep buried in a terminal transcript."* So here it is—hope it saves you a few trips to Developer Options too!
