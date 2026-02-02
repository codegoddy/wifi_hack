# Wi-Fi Pentest Tool - Emergency Recovery

If you closed the script early and your Wi-Fi is still disabled (no Wi-Fi icon in the top menu), follow these steps to restore your network.

### 1. Stop Monitor Mode

The script puts your Wi-Fi card into "Monitor Mode" which prevents normal internet connection. You need to change it back.

Replace `wlp0s20f3` with your interface name if it's different:

```bash
sudo airmon-ng stop wlp0s20f3mon
```

### 2. Restart Network Manager

The script stops the system's Network Manager to prevent interference. Restart it with:

```bash
sudo systemctl restart NetworkManager
```

---

### Full Recovery Command (Copy and Paste)

Run this single command to fix everything at once:

```bash
sudo airmon-ng stop wlp0s20f3mon && sudo systemctl restart NetworkManager
```

### Script Usage Reminders

- **Run as Sudo**: `sudo python3 wifi_pentest.py`
- **WPA Handshake**: Wait for the message in the top-right corner before hitting `Ctrl+C`.
- **Targeting**: If "everyone" doesn't get kicked, find a specific MAC address from the station list and use that when the script asks.
