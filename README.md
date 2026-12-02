# 🔋 Proxmox protection with an APC Smart-UPS 750 and NUT

## ✅ Purpose

Ensure a **clean automatic shutdown** of all VMs, then of the **Proxmox VE** server, during a power outage. The setup uses the **APC Smart-UPS 750 (USB)** and **NUT (Network UPS Tools)**.

---

## ⚡ Components

* **UPS**: APC Smart-UPS 750 (USB), NUT name `apc`
* **Proxmox VE host** (connected by USB, NUT server)
* **Proxmox Backup Server** (NUT client, plugged into the same UPS)
* **Software**: `nut`, `nut-client`, `jq`
* **Notifications**: Discord webhook
* **Custom scripts**: `/etc/nut/upssched-cmd.sh`

---

## 📅 How it works

| Event | Action |
| ------------------------------- | ------------------------------------------------------------ |
| On battery (`onbatt`) | Sends a Discord message with the full UPS state |
| Mains back (`online`) | Discord message "Retour secteur" |
| Low battery (`shutdown`) | Clean shutdown of the VMs (with `qm shutdown`), then of the PVE server |

---

## 🔧 Installation and configuration

### 1. Install the packages

```bash
apt update -y && apt install -y nut jq
```

### 2. UPS detection (USB)

```bash
nut-scanner -U
```

Confirm that the APC model is detected.

### 3. NUT configuration files

#### `/etc/nut/ups.conf`

```ini
[apc]
    driver = usbhid-ups
    port = auto
    desc = "APC Smart-UPS 750"
```

#### `/etc/nut/nut.conf`

```ini
MODE=netserver
```

The PVE host is the NUT server (`netserver`). The PBS host is a NUT client (`netclient`) on the same UPS. The PBS client configuration is not part of this repository.

#### `/etc/nut/upsd.users`

```ini
[monuser]
    password = <PASSWORD>
    upsmon master
```

#### `/etc/nut/upsmon.conf`

```ini
MONITOR apc@localhost 1 monuser <PASSWORD> master
NOTIFYCMD /sbin/upssched
```

#### `/etc/nut/upssched.conf`

```ini
CMDSCRIPT /etc/nut/upssched-cmd.sh
PIPEFN /var/run/nut/upssched.pipe
LOCKFN /var/run/nut/upssched.lock

AT COMMBAD * EXECUTE onbatt
AT COMMOK * EXECUTE online
AT LOWBATT * EXECUTE shutdown
```

### 4. Thresholds

The UPS reports `battery.runtime.low` = 600 s (`upsc apc@localhost battery.runtime.low`). The runtime warning of `upssched-cmd.sh` is sent below 750 s, so before this level.

---

## 🔢 Script `/etc/nut/upssched-cmd.sh`

### Included functions:

* Reading the UPS state with `upsc`
* Timestamped local log `/var/log/ups-shutdown.log`
* Discord webhook notification (Markdown format)
* Clean shutdown of all VMs with `qm shutdown`
* Wait for the complete shutdown of the VMs before `shutdown -h now`

### Safety:

The script contains a `SIMULATION=false` variable for the production mode.
If it is set to `true`, no real shutdown is performed (test mode).

### Permissions

```bash
chmod +x /etc/nut/upssched-cmd.sh
```

---

## 🚀 Discord notifications

Each event sends a message through the webhook (text or `markdown` block). The message text is in French, as in the script.

Example `onbatt`:

```markdown
⚠️ *pve* est passé sur **batterie** à **2025-07-29 09:10:22** 🔋
```

```
🖥️ Modèle : Smart-UPS 750
🔋 Charge batterie : <battery.charge> %
⏳ Autonomie estimée : <battery.runtime> sec
⚡ Charge appliquée : <ups.load> %
🔌 Entrée : <input.voltage> V → ⚡ Sortie : <output.voltage> V
🔋 Puissance : <ups.power> VA
💡 Statut UPS : <ups.status>
```

---

## 🛡️ Safe manual test

```bash
/etc/nut/upssched-cmd.sh onbatt
```

This checks the logs and Discord without running any shutdown.

---

## 🔺 Switch to production

```bash
nano /etc/nut/upssched-cmd.sh
# Replace: SIMULATION=true --> SIMULATION=false
```

Then restart NUT:

```bash
systemctl restart nut-server
systemctl restart nut-client
```

---

## 📄 Log

Local log file: `/var/log/ups-shutdown.log`
It contains all UPS events with timestamps.

---

## 💼 Author: Ssyleric, 2025-07-29. Updated for the APC Smart-UPS 750: 2026-12-02.
