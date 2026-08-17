# FaceDepot 4A + BioTime 9.5 Setup

Official backend for FaceDepot 4A is **BioTime 9.5** (ZKBioTime). Devices push attendance over **ADMS/PUSH**.

## Important (your Mac)

BioTime runs only on **Windows 10/11 or Windows Server 2016+** (64-bit).  
It will **not** install on macOS. Use one of:

1. A Windows PC on the same LAN as the FaceDepot 4A  
2. Windows VM (Parallels / UTM / VMware) with **bridged networking** so the device can reach the VM IP  
3. A Windows Server / always-on PC as the attendance server

Free license (vendor): up to **2 devices**, **500 users**, **1 mobile app**.

---

## Files in this folder

| File | Purpose |
|------|---------|
| `BioTime_v9.5.6_Build3206.exe` | Official BioTime installer (~394 MB) |
| `docs/` | BioTime manuals, API, device list |
| `docs/facedepot4a/` | FaceDepot 4A datasheet, UM, IG, QSG |

Re-download installer anytime:

```bash
curl -k -L -o BioTime_v9.5.6_Build3206.exe "https://zkteco.me/biotime95"
```

---

## 1. Install BioTime (on Windows)

1. Copy `BioTime_v9.5.6_Build3206.exe` to the Windows PC.
2. Run as Administrator ? follow wizard (PostgreSQL is included by default).
3. After install, open **BioTime Server Controller** and confirm all services are **Running**.
4. Open browser: `http://127.0.0.1:8088` (or the port shown in ADMS settings).
5. Default login is usually `admin` / `admin` — change it immediately.
6. In BioTime: **System ? Communication ? ADMS Settings** ? note **HTTP port** (often `8088`).
7. Allow that port in Windows Firewall (inbound TCP).

Find the Windows PC LAN IP (e.g. `192.168.1.50`):

```cmd
ipconfig
```

---

## 2. Network the FaceDepot 4A

1. Power on FaceDepot 4A and connect Ethernet (or Wi?Fi) to the **same LAN** as the BioTime PC.
2. On device: **Menu ? COMM ? Ethernet** (or Wi?Fi) ? set IP / DHCP so it can ping the BioTime PC.
3. On device: **Menu ? COMM ? Cloud Server Setting** (ADMS):

| Setting | Value |
|---------|--------|
| Enable Domain Name | OFF (unless you use a hostname) |
| Server Address | BioTime PC IP (e.g. `192.168.1.50`) |
| Server Port | BioTime ADMS port (e.g. `8088`) |
| Enable Proxy Server | OFF |
| HTTPS | Match BioTime (usually HTTP/OFF for LAN) |

4. Save. Device should start pushing to BioTime.

---

## 3. Add device in BioTime

1. BioTime ? **Device** ? **Device** ? **Add**.
2. Enter **Serial Number** exactly (device: **Menu ? System Info / About**).
3. Name the device (e.g. `Reception FaceDepot 4A`).
4. When online, status shows connected; punches appear under attendance / transactions.

Optional: enroll users on device or in BioTime, then sync templates.

---

## 4. Verify data recording

1. Punch once on FaceDepot 4A (face/fingerprint).
2. In BioTime check live punches / transaction log.
3. Build shifts/timetables and run attendance reports as needed.

Mobile apps (optional):

- iOS: [ZKBioTime](https://apps.apple.com/ae/app/zkbiotime/id1328240723)
- Android: [ZKBioTime](https://play.google.com/store/apps/details?id=com.ruanmeng.biotime)

Live demo (vendor): http://biotimedxb.com:8007 — `admin` / `admin`

---

## Troubleshooting

| Issue | Check |
|-------|--------|
| Device offline | Same subnet; correct server IP/port; Windows Firewall; BioTime services running |
| Wrong SN | Must match device System Info exactly |
| HTTPS fail | Use HTTP on LAN first; enable HTTPS only if firmware + BioTime both support it |
| No punches | Device Online; time/date correct on device; user enrolled |

---

## Next: Odoo

This folder is under `Modules (Odoo)/Fhiit ZKD`. After BioTime is recording, you can:

- Pull attendance via **BioTime 9.5 API** (`docs/BioTime_9.5_API_User_Manual.pdf`), or  
- Build/use an Odoo module that syncs BioTime punches into `hr.attendance`.

Say if you want the Odoo sync module next.
