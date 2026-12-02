---
layout: post
title: "Stop Re-Typing Wi-Fi ADB Ports: Auto-Discover Your Android Device with mDNS"
date: 2026-12-01
author: Mohit Bhalla
description: "When Android Studio drops Wireless Debugging after you lock your phone, use macOS Bonjour mDNS (_adb-tls-connect._tcp) to find your device's IP and random port in seconds."
tags: ["Android", "ADB", "macOS", "Developer Tools", "Productivity"]
permalink: /blog/wifi-adb-mdns-auto-discover/
---

If you use Android Wireless Debugging, you know the ritual: you lock your phone, grab coffee, come back to Android Studio, and your device has vanished from the target dropdown.

Worse, Android randomizes the Wireless Debugging port every time it restarts—so you end up unlocking your phone, digging into **Settings → Developer options → Wireless debugging**, reading a 5-digit port off a tiny screen, and typing `adb connect 192.168.x.x:xxxxx` all over again.

Here is the trick: **your phone is already broadcasting its current IP and random port over mDNS**. Even when `adb mdns services` returns nothing, macOS Bonjour can usually still see it.

## Why Wireless Debugging Drops (and How mDNS Helps)

Android 11+ Wireless Debugging advertises itself on your local network as the mDNS service type:

```text
_adb-tls-connect._tcp.local.
```

Sometimes ADB's built-in discovery daemon (`openscreen`) gets stuck or misses the advertisement after a sleep/lock cycle. Instead of guessing or reaching for your phone, query macOS's native Bonjour daemon (`dns-sd`) directly.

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

Drop this in your `~/.zshrc` so reconnecting takes one command and zero phone-unlocking:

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

  host_port=$(python3 -c "
import subprocess, re
p = subprocess.Popen(['dns-sd', '-L', '$instance', '_adb-tls-connect._tcp', 'local.'], stdout=subprocess.PIPE, text=True)
for line in p.stdout:
    m = re.search(r'can be reached at (\S+):(\d+)', line)
    if m:
        print(m.group(1).rstrip('.'), m.group(2)); p.terminate(); break
")
  host=${host_port% *}
  port=${host_port#* }

  ip=$(python3 -c "
import subprocess, re
p = subprocess.Popen(['dns-sd', '-G', 'v4', '$host'], stdout=subprocess.PIPE, text=True)
for line in p.stdout:
    m = re.search(r'(\d+\.\d+\.\d+\.\d+)', line)
    if m:
        print(m.group(1)); p.terminate(); break
")
  echo "Connecting to $ip:$port..."
  adb connect "$ip:$port"
}
```

Run `adb-wifi` whenever Android Studio loses sight of your phone—it discovers the current IP and port automatically.

## Two Bonus Tips

1. **Switch ADB to macOS native Bonjour:** Restart the ADB server with `ADB_MDNS_OPENSCREEN=0 adb start-server` if `adb mdns services` is consistently blank.
2. **When a lock kills the TLS socket:** If `adb connect` sees the IP:port but gets rejected after a deep sleep, toggle **Wireless debugging** off/on once—or if you want a connection that survives screen locks without port rotation, plug in USB once and run `adb tcpip 5555` + `adb connect <PHONE_IP>:5555`.
