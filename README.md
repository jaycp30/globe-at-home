# Fix: Globe@Home internet Can't Load AWS Console (and Other HTTPS Sites)

## Problem

Your Globe connection shows fast speedtest results but fails to load certain HTTPS sites — notably the AWS web console. Pages either time out or never fully load, while the same sites work fine on PLDT or other ISPs.

## Root Cause

Globe has a **PMTUD (Path MTU Discovery) black hole** somewhere in their routing path to international servers like AWS. A router in their network silently drops packets that are too large, instead of sending back a "fragmentation needed" message like it's supposed to.

The TLS handshake (the part that establishes a secure HTTPS connection) sends a Client Hello packet that's around 1566 bytes. That's too big for Globe's path, so it gets silently dropped and the connection just hangs forever.

This is why speedtest looks fine — it tests against a local Globe server in the Philippines and negotiates packet sizes gracefully. Real-world HTTPS traffic to international servers does not.

## Fix

Lower the MTU on your Mac's WiFi interface from 1500 to 1452. This keeps packets small enough to avoid the broken router in Globe's path.

---

## Steps (macOS)

### Step 1 — Find your active network interface

```bash
route get console.aws.amazon.com
```

Look for the `interface:` line. On most Macs this will be `en0` (WiFi).

### Step 2 — Apply the MTU fix temporarily to test it

```bash
sudo ifconfig en0 mtu 1452
```

Replace `en0` with your actual interface name if it differs.

### Step 3 — Verify the fix works

```bash
curl -v --max-time 15 https://console.aws.amazon.com 2>&1 | head -30
```

A working connection will show the TLS handshake completing:

```
TLSv1.3 (IN), TLS handshake, Server hello (2)
TLSv1.3 (IN), TLS handshake, Certificate (11)
TLSv1.3 (IN), TLS handshake, Finished (20)
```

If it still times out, try `1280` instead of `1452` and repeat.

### Step 4 — Make it permanent (survives reboots)

```bash
sudo tee /Library/LaunchDaemons/com.local.mtu.plist > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.mtu</string>
    <key>ProgramArguments</key>
    <array>
        <string>/sbin/ifconfig</string>
        <string>en0</string>
        <string>mtu</string>
        <string>1452</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
EOF

sudo chmod 644 /Library/LaunchDaemons/com.local.mtu.plist
sudo launchctl load /Library/LaunchDaemons/com.local.mtu.plist
```

This creates a launch daemon that automatically sets the MTU to 1452 every time your Mac boots.

### Step 5 — Confirm it's active

```bash
ifconfig en0 | grep mtu
```

Expected output:

```
en0: flags=8863<UP,BROADCAST,SMART,...> mtu 1452
```

You're done.

---

## Router-Level Fix (Covers All Devices on Your Network)

If you have admin access to your Globe router, you can set the MTU there instead. This fixes the problem for every device on your network — phones, tablets, other laptops — without touching each one individually.

1. Open a browser and go to `http://192.168.254.254`
2. Log in with your router admin credentials
3. Find **WAN Settings** or **Internet Settings**
4. Look for the **MTU** field and set it to `1452`
5. Save and apply

The exact menu location depends on your router model.

---

## Undoing the Fix

If you ever need to revert:

```bash
# Remove the permanent fix
sudo launchctl unload /Library/LaunchDaemons/com.local.mtu.plist
sudo rm /Library/LaunchDaemons/com.local.mtu.plist

# Reset MTU back to default for this session
sudo ifconfig en0 mtu 1500
```

---

## Notes

- This fix is specific to macOS. The same underlying issue exists on Windows/Linux but the steps to fix it differ.
- The MTU value `1452` is standard for PPPoE connections, which is what most Globe fiber setups use under the hood.
- This does not affect your connection speed. You will not notice any difference in performance.
- PLDT and other ISPs do not have this issue because their international routing handles packet sizes correctly.
