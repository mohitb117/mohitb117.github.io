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

## How mDNS + Bonjour Discovery Works End-to-End

When you enable Wireless Debugging on Android 11+, the phone's mDNS responder advertises its TLS endpoint on the local Wi-Fi multicast group (`224.0.0.251:5353`). On macOS, `mDNSResponder` (queried via `dns-sd`) caches those records even if ADB's own discovery daemon (`openscreen`) missed them:

<div style="margin: 1.5rem 0; overflow-x: auto;">
<svg viewBox="0 0 760 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="End-to-end mDNS and Bonjour Wi-Fi ADB discovery flow" style="width: 100%; max-width: 760px; height: auto; font-family: system-ui, -apple-system, sans-serif;">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#2563eb"/>
    </marker>
    <marker id="arrow-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#16a34a"/>
    </marker>
  </defs>

  <!-- Actors -->
  <rect x="20" y="16" width="190" height="48" rx="10" fill="#0f172a" stroke="#334155" stroke-width="1.5"/>
  <text x="115" y="38" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="700">Android Phone</text>
  <text x="115" y="54" text-anchor="middle" fill="#94a3b8" font-size="11">adbd (TLS) + mDNS</text>

  <rect x="285" y="16" width="190" height="48" rx="10" fill="#0f172a" stroke="#334155" stroke-width="1.5"/>
  <text x="380" y="38" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="700">macOS Bonjour</text>
  <text x="380" y="54" text-anchor="middle" fill="#94a3b8" font-size="11">mDNSResponder / dns-sd</text>

  <rect x="550" y="16" width="190" height="48" rx="10" fill="#0f172a" stroke="#334155" stroke-width="1.5"/>
  <text x="645" y="38" text-anchor="middle" fill="#f8fafc" font-size="13" font-weight="700">Mac Terminal / ADB</text>
  <text x="645" y="54" text-anchor="middle" fill="#94a3b8" font-size="11">adb connect (mTLS)</text>

  <!-- Lifelines -->
  <line x1="115" y1="64" x2="115" y2="340" stroke="#64748b" stroke-width="1.5" stroke-dasharray="5,5"/>
  <line x1="380" y1="64" x2="380" y2="340" stroke="#64748b" stroke-width="1.5" stroke-dasharray="5,5"/>
  <line x1="645" y1="64" x2="645" y2="340" stroke="#64748b" stroke-width="1.5" stroke-dasharray="5,5"/>

  <!-- Step 1: Phone advertises -->
  <line x1="115" y1="100" x2="375" y2="100" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow)"/>
  <rect x="135" y="76" width="225" height="20" rx="4" fill="#eff6ff"/>
  <text x="247" y="90" text-anchor="middle" fill="#1e3a8a" font-size="11" font-weight="600">1. Multicast _adb-tls-connect._tcp (5353)</text>

  <!-- Step 2: Browse -->
  <line x1="645" y1="145" x2="385" y2="145" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow)"/>
  <rect x="415" y="121" width="205" height="20" rx="4" fill="#eff6ff"/>
  <text x="517" y="135" text-anchor="middle" fill="#1e3a8a" font-size="11" font-weight="600">2. dns-sd -B → instance name</text>

  <!-- Step 3: Lookup SRV/TXT -->
  <line x1="645" y1="190" x2="385" y2="190" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow)"/>
  <rect x="405" y="166" width="225" height="20" rx="4" fill="#eff6ff"/>
  <text x="517" y="180" text-anchor="middle" fill="#1e3a8a" font-size="11" font-weight="600">3. dns-sd -L → host.local. : PORT</text>

  <!-- Step 4: Resolve A record -->
  <line x1="645" y1="235" x2="385" y2="235" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow)"/>
  <rect x="415" y="211" width="205" height="20" rx="4" fill="#eff6ff"/>
  <text x="517" y="225" text-anchor="middle" fill="#1e3a8a" font-size="11" font-weight="600">4. dns-sd -G v4 → 192.168.x.x</text>

  <!-- Step 5: Direct mTLS ADB -->
  <line x1="645" y1="290" x2="120" y2="290" stroke="#16a34a" stroke-width="2.5" marker-end="url(#arrow-green)"/>
  <rect x="215" y="264" width="330" height="22" rx="4" fill="#dcfce7"/>
  <text x="380" y="279" text-anchor="middle" fill="#14532d" font-size="11.5" font-weight="700">5. adb connect 192.168.x.x:PORT (mTLS w/ paired key)</text>

  <text x="380" y="325" text-anchor="middle" fill="#64748b" font-size="11">All discovery stays on local Wi-Fi; ADB commands require your paired RSA keypair.</text>
</svg>
</div>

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
