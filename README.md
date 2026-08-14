# Private VPN deployment guide — DigitalOcean + AmneziaWG 2.x for up to 10 devices

Verified against current official documentation on 14 August 2026.

```text
                    DigitalOcean VPS
                     Frankfurt FRA1
                           │
                  AmneziaWG 2.x server
                           │
             ├── user01-iphone.conf → Device 1 (unique key)
             ├── user02-iphone.conf → Device 2 (unique key)
             ├── ...
             └── user10-iphone.conf → Device 10 (unique key)
```

Recommended architecture:

```text
iPhone or other supported client device
  → Oman Wi-Fi/mobile ISP
  → obfuscated encrypted AmneziaWG tunnel
  → private DigitalOcean VPS outside Oman
  → Internet
```

## Decisions before starting

### VPS region

My recommendation:

1. **First choice: Frankfurt, Germany — `FRA1`.**
2. **Second choice: Amsterdam, Netherlands — `AMS3`.**
3. Try Singapore — `SGP1` — only if your particular Oman ISP routes poorly to Europe.

Frankfurt is the best initial balance of distance from Oman, common Gulf-to-Europe routing, hosting reliability, and a country where TikTok is normally accessible. Amsterdam is a very similar fallback on a different network path.

Singapore may occasionally perform better on an ISP with strong eastbound routing, but it is usually not compelling enough to choose before testing Frankfurt. Avoid Bangalore for this use case: although geographically closer, India has blocked access to TikTok. DigitalOcean currently offers Frankfurt, Amsterdam, Singapore and Bangalore among its regions. [DigitalOcean regional availability](https://docs.digitalocean.com/platform/regional-availability/), [Government of India app-blocking announcement](https://www.pib.gov.in/newsite/PrintRelease.aspx?lang=2&reg=48&relid=209803).

Routing is ISP-specific, so this is an informed starting choice rather than a latency guarantee.

### VPS operating system and size

Use:

- Ubuntu Server **24.04 LTS x64/AMD64**
- Basic/Shared CPU, Regular
- 1 vCPU
- 1 GiB RAM
- 25 GiB SSD
- 1,000 GiB monthly transfer
- Public IPv4 enabled
- Public IPv6 unnecessary

Do **not** select Ubuntu 26.04 yet. Although DigitalOcean now offers it, Amnezia currently lists Ubuntu 22.04 and 24.04 as officially supported. It requires x86-64, 1 vCPU, 1 GB RAM, 10 GB storage and public IPv4; ARM64 is currently not supported by the self-hosted installer. [Amnezia VPS requirements](https://docs.amnezia.org/documentation/supported-linux-os-for-vps/).

DigitalOcean’s current 1 GiB Basic Droplet is $6/month with 1,000 GiB transfer. It can be configured with separate profiles for up to 10 private devices and is a sensible starting size when only a few devices are active at once. Ten devices streaming simultaneously may require the larger 2 vCPU/2 GiB plan, and sustained high-resolution video can consume the transfer allowance. [DigitalOcean pricing](https://www.digitalocean.com/pricing/droplets).

On DigitalOcean's **Choose a Droplet Plan** screen, the exact selection for this guide is:

```text
Droplet Plan: Basic (Shared CPU)
CPU Option:   Regular (SSD)
Plan:         $6.00/month
Resources:    1 vCPU, 1 GB RAM, 25 GB SSD, 1,000 GB transfer
```

The interface may initially select the **$4/month** plan. Do not leave that plan selected: its 512 MB RAM is below Amnezia's supported 1 GB minimum and is too constrained for a dependable Docker-based installation. Click the radio button beside **$6.00/month** instead.

Premium AMD, Premium Intel, General Purpose and CPU-Optimized plans are unnecessary for a small private deployment. Start with $6 and resize only when actual usage requires it:

| Expected usage | Suggested plan |
|---|---|
| Up to 10 configured devices; a few active at once | $6: 1 vCPU, 1 GB RAM |
| 6–9 devices regularly active together | Try $6 first and monitor CPU/transfer |
| 10–20 devices regularly active together | $18: 2 vCPU, 2 GB RAM |
| More than 20 devices regularly active together | $24 plan or multiple VPSs |

This guide intentionally documents a maximum of 10 configured devices. AmneziaWG technically supports up to 254 separate configurations on one server, but that is a protocol/address-pool ceiling—not a realistic capacity target for the $6 Droplet. Give every physical device its own separately generated profile, private key and descriptive name. Never copy one device's profile to another. For ten or more simultaneous users, Amnezia recommends at least 2 vCPU and 2 GB RAM. [Amnezia VPS requirements](https://docs.amnezia.org/documentation/supported-linux-os-for-vps/), [Amnezia configuration limit](https://docs.amnezia.org/troubleshooting/error-codes/).

### Client applications

Use both of these where indicated:

- Desktop administrator: **AmneziaVPN** on Windows or macOS
- Primary iPhone client: **AmneziaWG** from the App Store

The native AmneziaWG app is the simplest iPhone client for AmneziaWG 2.x and supports native iOS On-Demand rules. For XRay Reality or OpenVPN over Cloak fallbacks, use the full **AmneziaVPN** iOS app instead.

Current official links:

- [AmneziaVPN downloads](https://amnezia.org/en/downloads)
- [AmneziaVPN GitHub releases](https://github.com/amnezia-vpn/amnezia-client/releases)
- [AmneziaWG for iPhone](https://apps.apple.com/app/amneziawg/id6478942365)

AmneziaWG requires iOS 15 or later. The App Store version was 2.0.2 when checked and supports AmneziaWG 2.x.

---

# Part 1 — Create the VPS

## 1. Create an SSH key on your computer

Use a dedicated SSH key so it is easy to identify and replace later.

### macOS

Open Terminal and run:

```bash
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/amnezia-do -C "amnezia-digitalocean"
```

When prompted, enter a strong passphrase and record it in your password manager.

Display the public key:

```bash
cat ~/.ssh/amnezia-do.pub
```

Copy the entire line beginning with `ssh-ed25519`.

Your files are:

```text
~/.ssh/amnezia-do       private key — secret
~/.ssh/amnezia-do.pub   public key — safe to upload
```

### Windows 10/11

Open PowerShell and run:

```powershell
ssh-keygen -t ed25519 -a 64 -f "$env:USERPROFILE\.ssh\amnezia-do" -C "amnezia-digitalocean"
```

Enter a strong passphrase.

Display the public key:

```powershell
Get-Content "$env:USERPROFILE\.ssh\amnezia-do.pub"
```

Copy the entire `ssh-ed25519 ...` line.

Never upload or paste the private file named `amnezia-do`; only upload `amnezia-do.pub`.

## 2. Create the DigitalOcean Droplet

1. Sign in to the [DigitalOcean Control Panel](https://cloud.digitalocean.com/).
2. Create a project such as `Personal VPN`.
3. Click **Create → Droplets**. DigitalOcean documents the current form here: [Create a Droplet](https://docs.digitalocean.com/products/droplets/how-to/create/).
4. Under **Choose Region**, select **Frankfurt**, datacenter `FRA1`.
5. Under **Choose an Image**, select **OS → Ubuntu → 24.04 LTS x64**. Do not choose a Docker Marketplace image; Amnezia installs Docker itself.
6. Under **Choose a Droplet Plan**, make these selections in order:
   - **Basic — Shared CPU**
   - **Regular — Disk Type: SSD**
   - **$6.00/month — 1 vCPU, 1 GB RAM, 25 GB SSD, 1,000 GB transfer**

   **Important:** DigitalOcean may preselect the $4/month radio button. Change it to $6. The $4 plan has only 512 MB RAM and does not meet Amnezia's 1 GB minimum. Do not select Premium AMD, Premium Intel, General Purpose or CPU-Optimized for this small private deployment.
7. Keep **Public IPv4** enabled. Public IPv6 can remain disabled.
8. Under authentication, select **SSH Key**, click **Add SSH Key**, paste the public key, and name it `amnezia-do`.
9. Backups are optional. They increase cost and are not essential for a rebuildable personal VPN.
10. Set the hostname to `amnezia-fra1`.
11. Create one Droplet and wait until its status is running.

## 3. Record the public IP

On the Droplet page, copy its public IPv4 address and record it securely:

```text
VPN VPS IPv4: 203.0.113.25
Region: DigitalOcean FRA1
OS: Ubuntu 24.04 LTS x64
SSH user: root
SSH key: amnezia-do
```

## 4. Test SSH

Replace `203.0.113.25` with your real address.

### macOS

```bash
ssh -i ~/.ssh/amnezia-do root@203.0.113.25
```

### Windows PowerShell

```powershell
ssh -i "$env:USERPROFILE\.ssh\amnezia-do" root@203.0.113.25
```

On first connection, enter `yes`, then enter the SSH key passphrase. Expected result:

```text
Welcome to Ubuntu 24.04 LTS
root@amnezia-fra1:~#
```

Run:

```bash
hostnamectl
uname -m
free -h
df -h /
```

Expected important values:

- Architecture: `x86_64`
- Memory: approximately 1 GiB
- Disk: approximately 25 GiB

### STOP AND VERIFY

Do not proceed until you can SSH into the Droplet using the key, see Ubuntu 24.04, see architecture `x86_64`, and identify the public IPv4 address. Keep this SSH session open.

---

# Part 2 — Basic VPS security

The objective is key-only SSH, security updates and an external firewall without introducing host firewall/Docker conflicts.

## 1. Update Ubuntu

Inside the SSH session, as `root`, run:

```bash
apt update
DEBIAN_FRONTEND=noninteractive apt full-upgrade -y
apt install -y unattended-upgrades ca-certificates curl sudo
systemctl enable --now unattended-upgrades
```

Check whether a reboot is required:

```bash
test -f /var/run/reboot-required && echo "REBOOT REQUIRED" || echo "No reboot required"
```

If required, run `reboot`, wait about one minute, and reconnect. Check automatic updates:

```bash
systemctl is-enabled unattended-upgrades
apt-config dump | grep -i 'APT::Periodic::Unattended-Upgrade'
```

Expected results include `enabled` and `APT::Periodic::Unattended-Upgrade "1";`.

## 2. Add a small swap file

```bash
if ! swapon --show | grep -q .; then
  fallocate -l 1G /swapfile
  chmod 600 /swapfile
  mkswap /swapfile
  swapon /swapfile
  grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
fi
```

Verify:

```bash
swapon --show
free -h
```

## 3. Enforce SSH key-only access

```bash
printf '%s\n' \
  'PasswordAuthentication no' \
  'KbdInteractiveAuthentication no' \
  'PermitRootLogin prohibit-password' \
  'MaxAuthTries 3' \
  'X11Forwarding no' \
  > /etc/ssh/sshd_config.d/99-amnezia-hardening.conf
```

Validate and reload:

```bash
/usr/sbin/sshd -t
systemctl reload ssh
/usr/sbin/sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|maxauthtries|x11forwarding)'
```

Expected effective settings:

```text
passwordauthentication no
kbdinteractiveauthentication no
permitrootlogin without-password
maxauthtries 3
x11forwarding no
```

Depending on the installed OpenSSH version, the `permitrootlogin` line may instead display:

```text
permitrootlogin prohibit-password
```

Both outputs are correct and equivalent here: root password login is disabled, while root login using the authorized SSH key remains allowed. Also, `/usr/sbin/sshd -t` succeeding with **no output** is the expected result; it means the SSH configuration syntax is valid.

### STOP AND VERIFY

Keep the current session open. Open a second Terminal/PowerShell window and confirm a new key-based login still works:

macOS:

```bash
ssh -i ~/.ssh/amnezia-do root@YOUR_VPS_IP
```

Windows PowerShell:

```powershell
ssh -i "$env:USERPROFILE\.ssh\amnezia-do" root@YOUR_VPS_IP
```

Expected result:

```text
root@amnezia-fra1:~#
```

Only close the original session after this second session succeeds. If it fails, leave the original session open and correct the SSH configuration before doing anything else.

## 4. Create a DigitalOcean Cloud Firewall

Use DigitalOcean’s firewall rather than enabling UFW. Amnezia deploys Docker containers and manages host packet rules; an additional UFW policy can create confusing Docker/firewall interactions. DigitalOcean’s stateful firewall filters traffic before it reaches the Droplet. [DigitalOcean firewall documentation](https://docs.digitalocean.com/products/networking/firewalls/how-to/create/).

1. Open **Networking → Firewalls**.
2. Click **Create Firewall**.
3. Name it `amnezia-vpn-firewall`.
4. Configure inbound rules:

| Type | Protocol | Port | Source |
|---|---:|---:|---|
| SSH | TCP | 22 | All IPv4 and All IPv6 |
| Custom | UDP | 585 | All IPv4 and All IPv6 |

5. Leave the standard outbound rules allowing all TCP, UDP and ICMP traffic.
6. Apply it to `amnezia-fra1` and create the firewall.

Port 22 is exposed globally, but password authentication is disabled and only possession of your private key permits login. Restricting SSH to a home IP would be stronger, but can lock you out when your ISP changes your address or while travelling.

Do not open every port. Later, if you add XRay, add TCP 443.

---

# Part 3 — Install AmneziaVPN and AmneziaWG 2.x

Amnezia’s supported workflow is to let its desktop application connect over SSH, install Docker and deploy the server container automatically. Do not manually install an unofficial AmneziaWG script. [Official self-hosted installation instructions](https://docs.amnezia.org/documentation/instructions/install-vpn-on-server/).

## 1. Install the desktop application

Download the current stable **AmneziaVPN** desktop application from:

- [Official download page](https://amnezia.org/en/downloads)
- [Official GitHub releases](https://github.com/amnezia-vpn/amnezia-client/releases)

Use AmneziaVPN **4.8.12.9 or later**. Prefer whatever newer stable release is displayed.

On Windows, install the x64 release, approve its network adapter, and start AmneziaVPN. On macOS, install the signed application, approve it under **System Settings → Privacy & Security** if needed, and approve its VPN/network extension.

## 2. Add the server

1. In AmneziaVPN, select **Get Started** or the **+** icon.
2. Select **Self-hosted VPN**.
3. Enter the server IPv4, SSH port `22`, and username `root`.
4. The field labelled **Password or SSH private key** expects the **contents of the private key**, not its filesystem path. Do not type `/Users/.../.ssh/amnezia-do` or `C:\Users\...\.ssh\amnezia-do` into this field.
5. Verify the key file has complete boundary lines without displaying its secret body:

   macOS:

   ```bash
   head -n 1 ~/.ssh/amnezia-do
   tail -n 1 ~/.ssh/amnezia-do
   ```

   Expected:

   ```text
   -----BEGIN OPENSSH PRIVATE KEY-----
   -----END OPENSSH PRIVATE KEY-----
   ```

   A compatible RSA PEM key instead displays `BEGIN RSA PRIVATE KEY` and `END RSA PRIVATE KEY`.

6. Copy the complete private-key text to the local clipboard:

   macOS:

   ```bash
   pbcopy < ~/.ssh/amnezia-do
   ```

   Windows PowerShell:

   ```powershell
   Get-Content -Raw "$env:USERPROFILE\.ssh\amnezia-do" | Set-Clipboard
   ```

7. Paste that complete text into **Password or SSH private key**. The pasted value must include the `BEGIN` and `END` lines. The field hides the value because it is a secret.
8. Click **Continue**. If the application requests the key passphrase, enter it.
9. After the SSH connection succeeds, clear the clipboard:

   macOS:

   ```bash
   printf '' | pbcopy
   ```

   Windows PowerShell:

   ```powershell
   Set-Clipboard -Value $null
   ```

Never paste the private key into chat, email, issue trackers, screenshots, documentation, or any website. Copy it only from your own local file into your local AmneziaVPN application.

### If Error 300 still appears

First confirm terminal SSH still works. If it does, the server, firewall and authorized public key are good, and the remaining issue is normally the pasted key text, an encrypted key the current app cannot unlock, or an unsupported encoding. Amnezia documents Error 300 as an SSH request denial caused by incorrect connection data, resources, or an outdated application. Update AmneziaVPN before continuing. [Amnezia Error 300 guidance](https://docs.amnezia.org/troubleshooting/error-codes/).

If the current app cannot use the passphrase-protected Ed25519 key, create a separate, unencrypted **Amnezia-only RSA key in PEM format**. This fallback is less ideal than a passphrase-protected key, so keep it protected by macOS FileVault or Windows BitLocker, permissions `600`, and revoke it if the computer is lost.

On macOS, generate the fallback locally:

```bash
ssh-keygen -t rsa -b 4096 -m PEM -N '' \
  -f ~/.ssh/amnezia-app-do -C "amnezia-app-digitalocean"
chmod 600 ~/.ssh/amnezia-app-do
```

Add its **public** key to the server using the original working key; replace `YOUR_VPS_IP`:

```bash
cat ~/.ssh/amnezia-app-do.pub | \
  ssh -i ~/.ssh/amnezia-do root@YOUR_VPS_IP \
  'umask 077; mkdir -p /root/.ssh; cat >> /root/.ssh/authorized_keys'
```

Verify the fallback key before giving it to AmneziaVPN:

```bash
ssh -i ~/.ssh/amnezia-app-do root@YOUR_VPS_IP
```

Then copy and paste the actual PEM text:

```bash
pbcopy < ~/.ssh/amnezia-app-do
```

After Amnezia connects, clear the clipboard with `printf '' | pbcopy`.

If labels move in a newer release, follow the `Self-hosted VPN` workflow and choose the corresponding IP address, SSH username and private-key fields.

## 3. Install AmneziaWG

1. Select **Automatic** installation.
2. Continue and wait for installation to finish.
3. Do not interrupt the computer or close the application.

Amnezia connects over SSH, installs Docker, creates its server container, generates encryption/protocol parameters and adds a full-access administrator connection to the desktop app.

### If Error 1200 appears: `QFile error: The file could not be opened`

Reaching the **Choose Installation Type** screen confirms that the SSH details were accepted. Error 1200 at this point is a local AmneziaVPN file-open/application-state error, not evidence that the DigitalOcean firewall or SSH server failed.

Follow Amnezia's official recovery sequence exactly:

1. Close the Error 1200 dialog.
2. Return to AmneziaVPN's main screen.
3. Open the **⚙️ Settings** icon on the bottom bar.
4. Select **Close application**. Do not rely only on the red macOS window button; use AmneziaVPN's own close command so its background process also exits.
5. Launch AmneziaVPN again from Applications.
6. Select the saved server connection and retry **Automatic** installation.

Do not change SSH settings, reopen password login, rebuild the Droplet, or delete the server for this error. [Official Amnezia Error 1200 guidance](https://docs.amnezia.org/troubleshooting/error-codes/).

If Error 1200 repeats after the in-app restart:

1. Update AmneziaVPN to the latest stable release.
2. Restart macOS once and retry.
3. Confirm macOS has free disk space and that AmneziaVPN is installed in `/Applications`, rather than being run directly from a mounted DMG or Downloads folder.
4. If it still repeats, stop and contact Amnezia Self-hosted support with the application version, macOS version and Error 1200. Do not send them the SSH private key.

## 4. Confirm it is AmneziaWG 2.x

1. Select the server connection.
2. Open the gear icon beside it.
3. Open the protocol list/settings.
4. Confirm it shows **AmneziaWG**, not **AmneziaWG Legacy**.

In AmneziaVPN 4.8.12.9 and later, `AmneziaWG` means current 2.x and `AmneziaWG Legacy` means old 1.x. Version 2.x needs newly generated guest configurations. [AmneziaWG 2.0 documentation](https://docs.amnezia.org/documentation/instructions/new-amneziawg-selfhosted/).

## 5. Change the UDP port before creating phone profiles

Confirm UDP 585 is unused. In SSH:

```bash
ss -lunp | grep -E '[:.]585[[:space:]]' || echo "UDP 585 appears free"
```

Then in AmneziaVPN:

1. Select the server and open the gear icon.
2. Select **AmneziaWG → AmneziaWG server settings**.
3. Change the listening port to `585` and save.

Port 1234 is a reasonable alternative. Changing server settings can invalidate existing guest profiles, which is why this comes before creating them.

## 6. Recommended settings

Use AmneziaWG 2.x over UDP, server port 585, all-traffic routing and Amnezia’s generated/default DNS setting. Retain all generated `Jc`, `Jmin`, `Jmax`, `S1–S4`, `H1–H4`, and `I1–I5` values. Do not copy random values from online guides.

### STOP AND VERIFY

Connect from the desktop application, open [ipinfo.io](https://ipinfo.io), confirm the public IP belongs to the Droplet/Germany, then disconnect before creating profiles.

---

# Part 4 — Create up to 10 separate device profiles and keys

A guest profile is protocol-specific, usable by one device and revocable. Each generated configuration gets its own private key. [Official guest-access documentation](https://docs.amnezia.org/documentation/instructions/share-connection/).

Do not give client devices full server-management access. Create one guest profile for every physical device, even when several devices belong to the same person.

## 1. Choose unique device names

Use a consistent, descriptive naming convention. For example:

```text
user01-iphone
user02-iphone
user03-ipad
user04-macbook
...
user10-iphone
```

The names are labels for administration; they do not grant access by themselves. Avoid names that reveal unnecessary personal information if screenshots or backups might be shared.

## 2. Create the first device profile

1. Open the **Share** icon—the three connected dots on the bottom bar.
2. Enter the unique device name, such as `user01-iphone`.
3. Select the DigitalOcean server and **AmneziaWG**.
4. Select **AmneziaWG native format**.
5. Click **Share**, save the `.conf`, and give the file the matching name, such as `user01-iphone.conf`.

## 3. Repeat separately for every additional device

Repeat the complete Share operation for `user02-iphone`, `user03-iphone` and so on, up to `user10-iphone` if needed. Select the same server, protocol and native format each time.

**Never duplicate or reuse a `.conf` file.** Renaming a copy does not create a new user or private key. Every physical device must receive a configuration generated separately through Amnezia.

## 4. Verify the device list

In **Share → Users**, select the server and AmneziaWG. Confirm that there is exactly one uniquely named entry for each configured device. Any device can then be revoked without disconnecting the others.

## 5. QR-code limitation

- **For the AmneziaVPN app:** `vpn://...` key; QR scanning is supported.
- **AmneziaWG native format:** `.conf`; QR scanning is currently not supported by Amnezia’s Share workflow.

For this native setup, transfer each `.conf` file securely and only to its matching device. [Official format and QR explanation](https://docs.amnezia.org/documentation/instructions/share-connection/).

---

# Part 5 — Configure each iPhone

Use AirDrop, encrypted local transfer, or an end-to-end encrypted password-manager file vault. Do not use email, SMS, messaging apps as permanent storage, public cloud links, or unencrypted shared folders. Each `.conf` contains a private VPN key.

Repeat these steps separately on every iPhone:

1. Install [AmneziaWG](https://apps.apple.com/app/amneziawg/id6478942365) and confirm the developer is Privacy Technologies/Amnezia.
2. Securely transfer only that device's matching file—for example, send `user01-iphone.conf` only to the device named `user01-iphone`—and save it temporarily in Files.
3. In AmneziaWG, tap **Add a tunnel → Create from file or archive** and locate the file.
4. If a tap previews it, press and hold it, then choose **Share → AmneziaWG**. Tap **More** if needed.
5. Enable the tunnel switch.
6. Tap **Allow** when iOS asks to add a VPN configuration and authenticate if requested.
7. Confirm the switch is green and Control Center or **Settings → VPN** shows connected.
8. Delete the loose `.conf` from Files and Recently Deleted after successful import.
9. Repeat with the next separately generated configuration on the next device. Never import the same configuration on two devices.

Official iOS import instructions: [How to use the AmneziaWG app](https://docs.amnezia.org/documentation/instructions/use-amneziawg-app/).

On Face ID iPhones, the VPN indicator may not remain visible in the narrow status bar. Use Control Center or Settings to verify it.

### STOP AND VERIFY

Every configured device must connect independently. Turning one device off must not disconnect another, and every device must use its own differently named profile and private key.

---

# Part 6 — Test the VPN

Run this on each configured phone.

1. Disconnect the VPN and open [ipinfo.io](https://ipinfo.io). Record the Oman ISP IP/country.
2. Run [Cloudflare Speed Test](https://speed.cloudflare.com) and record latency, download and upload.
3. Connect the correct AmneziaWG tunnel and wait 5–10 seconds.
4. Refresh `ipinfo.io`. The IP must change to the Droplet/DigitalOcean and Germany, not remain with the Oman ISP.
5. Test several Safari sites and TikTok, including sustained video playback.
6. Test on normal Oman Wi-Fi for at least ten minutes.
7. Disconnect, disable Wi-Fi, connect through Oman mobile data, reconnect the VPN and repeat the tests.

A VPN changes network location, but TikTok may also consider account region, SIM country, cached state and device settings.

Measure direct VPS latency from a computer:

```bash
# macOS
ping -c 10 YOUR_VPS_IP
```

```powershell
# Windows
ping -n 10 YOUR_VPS_IP
```

This measures the route to the VPS, not TikTok’s application servers. Lower VPN speed than direct ISP speed is normal; investigate significant packet loss, extreme jitter, insufficient video throughput, or a connected tunnel with no working sites.

---

# Part 7 — Best everyday iPhone configuration

## Manual connection — recommended initially

For the first week, leave On-Demand disabled. Open AmneziaWG when needed and turn it off afterward. This avoids unnecessarily routing local, banking or government services through Germany.

## Auto-connect on mobile data

The current AmneziaWG iOS application has native On-Demand controls for cellular/non-Wi-Fi and Wi-Fi interfaces. [Current official iOS source](https://raw.githubusercontent.com/amnezia-vpn/amneziawg-apple/master/Sources/WireGuardApp/UI/iOS/ViewController/TunnelEditTableViewController.swift).

1. Open/edit the tunnel.
2. Scroll to the **On-Demand** section.
3. Enable the non-Wi-Fi/cellular option.
4. Leave Wi-Fi disabled if automatic VPN is wanted only on mobile data.
5. Save.

## Auto-connect on untrusted Wi-Fi

The current client supports any Wi-Fi, only specified SSIDs, or every Wi-Fi except specified SSIDs. [SSID rule implementation](https://raw.githubusercontent.com/amnezia-vpn/amneziawg-apple/master/Sources/WireGuardApp/UI/iOS/ViewController/SSIDOptionEditTableViewController.swift).

1. Edit the tunnel and enable Wi-Fi On-Demand.
2. Open the SSID selection row.
3. Choose the option meaning **except specified SSIDs**.
4. Add the trusted home Wi-Fi SSID exactly and save.
5. Test it on trusted and untrusted networks.

## Split tunnelling on iOS

| Feature | Current iOS support |
|---|---|
| Manual full-tunnel connection | Yes |
| On-Demand by cellular/Wi-Fi/SSID in native AmneziaWG | Yes |
| IP/subnet split tunnelling in full AmneziaVPN | Yes |
| Per-app split tunnelling | **No** |
| “Only TikTok app uses VPN” | **No** |
| Domain-only routing that follows changing TikTok IPs | Not reliably |

The full AmneziaVPN iOS application supports split tunnelling by IPv4 addresses/subnets, but not individual apps. Large services use changing IP ranges and CDNs, so TikTok-only address lists can be unreliable. [Official split-tunnelling matrix](https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/).

---

# Part 8 — What to do if Oman blocks it

```text
VPN works
  └─ Keep using it; do not tune working parameters.

VPN suddenly stops
  ├─ Test Wi-Fi versus mobile data
  ├─ Test another configured device
  ├─ Can you SSH to the VPS?
  │    ├─ Yes → likely protocol/UDP issue
  │    └─ No  → test SSH from another network/VPN
  ├─ Restart client and server
  ├─ Adjust AWG connection signature
  ├─ Change AWG UDP port
  ├─ Deploy XRay Reality TCP/443
  ├─ Try OpenVPN over Cloak
  └─ Replace VPS IP only after confirming IP-level blocking
```

## 1. Rule out client/network problems

Toggle the tunnel, restart AmneziaWG and the affected device, confirm direct internet works, test another configured device, then test home Wi-Fi, mobile data and another Wi-Fi. If one device works, the server/IP is not generally blocked. If only one network fails, do not replace the VPS immediately.

## 2. Test the VPS

SSH in and run:

```bash
uptime
free -h
df -h /
systemctl is-active docker
docker ps
ss -lunp
```

Expected: Docker active, disk not full, Amnezia containers present and an AmneziaWG UDP listener/port mapping.

Official diagnostic command:

```bash
curl -fsSL https://raw.githubusercontent.com/amnezia-vpn/amnezia-client/dev/client/server_scripts/check_server.sh | sh
```

Review output before sharing it. Reboot safely with `reboot`, wait one minute and test again.

## 3. Tune AmneziaWG before changing IP

In desktop AmneziaVPN, open **AmneziaWG connection settings** rather than server settings. If `Jc` is below 6, set it to `6`, save and test. If needed, test the current `I1` signature recommended on [Amnezia’s official troubleshooting page](https://docs.amnezia.org/troubleshooting/self-hosted-amneziawg-not-working/) rather than copying a stale value.

Connection-side `Jc`/`I1–I5` tests do not necessarily require new profiles. Server-side parameters or port changes can invalidate them.

## 4. Try another low UDP port

1. Change server UDP 585 to 1234.
2. Add inbound UDP 1234 to the DigitalOcean firewall.
3. Regenerate the configuration for every device that should continue using the VPN.
4. Replace the installed profiles on those devices and test Wi-Fi/mobile data.
5. Remove UDP 585 after migration.

## 5. Install XRay VLESS Reality

If UDP appears blocked but HTTPS works, XRay Reality is the strongest next choice. It uses TCP, normally port 443, resembles legitimate TLS and is designed to resist DPI and active probing. [Official XRay documentation](https://docs.amnezia.org/documentation/xray/).

1. In desktop AmneziaVPN, open the server gear icon and **Protocols**.
2. Select/download **XRay** and install it.
3. Keep TCP port `443`.
4. Choose a large, stable international HTTPS camouflage/SNI site accessible directly from Oman and without a login form on its selected front page.
5. Leave generated cryptographic settings unchanged.
6. Add inbound TCP 443 from all IPv4/IPv6 to the DigitalOcean firewall.
7. Install the full **AmneziaVPN** app on every iPhone that needs this fallback; XRay does not work in the AmneziaWG-only app.
8. Generate a separate guest entry for each device, such as `user01-iphone-xray` and `user02-iphone-xray`, in the format **for the AmneziaVPN app**.
9. Import each `vpn://` key, `.vpn` file or QR code only into its matching device.

## 6. OpenVPN over Cloak

Use this after XRay. It uses TCP, masks OpenVPN as web traffic and resists active probing, but is slower and uses more battery. [Official protocol descriptions](https://docs.amnezia.org/documentation/protocols-info/).

Install it through Protocols and prefer TCP 443. XRay and Cloak cannot both listen on TCP 443: temporarily remove/disable one or place one on another TCP port, accepting that a non-443 service may be easier to distinguish. Generate one separate guest configuration for every device and import each into the full AmneziaVPN app on its matching device.

Protocol priority:

1. **AmneziaWG 2.x** — fastest, efficient, obfuscated UDP.
2. **XRay VLESS Reality TCP/443** — strongest next choice when UDP/AWG is filtered.
3. **OpenVPN over Cloak TCP/443** — masked but heavier/slower.
4. Plain protocols only for diagnosis, not normal use.

---

# Part 9 — If the VPS IP itself is blocked

Treat this as IP blocking only if SSH and VPN fail from the affected Oman ISP, DigitalOcean shows the server running, its console works, it is reachable through another network/VPN, and protocol/port changes cannot help.

## Replacement procedure

1. Keep the old Droplet running.
2. Create a new Ubuntu 24.04 x64, 1 GiB Droplet in FRA1; use AMS3 if a wider Frankfurt range appears blocked.
3. Record the new IPv4 and apply TCP 22/UDP 585 firewall rules.
4. Repeat hardening and install AmneziaWG 2.x.
5. Set UDP 585 and generate fresh, uniquely named profiles for every device that needs access.
6. Import and test each profile on Wi-Fi and mobile data.
7. Keep old profiles temporarily renamed `OLD`.
8. Confirm the replacement for at least one day.
9. Revoke old profiles and destroy the old Droplet.
10. Remove the old firewall if unused.

Deleting the old Droplet is irreversible; verify the replacement first.

## Can DigitalOcean replace the primary IP in place?

There is no simple primary-IPv4 rotation button. Rebooting or rebuilding the same Droplet does not reliably provide a new primary IP.

A DigitalOcean Reserved IP is an additional address, not a simple primary-IP replacement. You must update endpoints/profiles, and outbound traffic still uses the original address unless separately configured. See [Reserved IP quickstart](https://docs.digitalocean.com/products/networking/reserved-ips/getting-started/quickstart/) and [outbound routing](https://docs.digitalocean.com/products/networking/reserved-ips/how-to/outbound-traffic/). For a small private deployment, a clean replacement Droplet is safer and simpler.

---

# Part 10 — Backup and recovery

Record securely:

```text
DigitalOcean account/project
Droplet name and region
VPS public IPv4
Ubuntu version
SSH username and port
AmneziaWG UDP port
Firewall name/rules
```

Back up securely:

```text
SSH private/public keys
AmneziaVPN application backup
user01-iphone.conf through user10-iphone.conf, as applicable
Any XRay/Cloak guest keys
This recovery guide
```

In desktop AmneziaVPN, use **Settings → Backup → Make a backup**. Restore with **Restore from backup** and update the destination app first. [Official backup procedure](https://docs.amnezia.org/documentation/instructions/backup-and-restore/).

Use an encrypted password-manager vault, encrypted external drive, encrypted disk image, or BitLocker/FileVault-protected storage plus file encryption. Keep two encrypted offline copies and do not store the encryption password beside them.

Do not email private keys, store them in unprotected Notes/Downloads, use public/shared cloud folders, or give the full-access administrator backup to a client device.

If the VPS is deleted, a fresh server may still require a new Droplet, new Amnezia installation, new guest profiles and reimport on every device.

---

# Part 11 — Minimal monthly maintenance

Once a month:

```bash
apt update
apt list --upgradable
DEBIAN_FRONTEND=noninteractive apt upgrade -y
df -h /
free -h
systemctl is-active docker
docker ps
```

If required:

```bash
test -f /var/run/reboot-required && reboot
```

Also update desktop AmneziaVPN and the client apps, confirm every client still connects, verify the public IP changes, and check DigitalOcean billing/transfer use. Do not manually modify Amnezia containers unless the official application instructs you to update or reinstall a protocol.

---

# Part 12 — Keep DigitalOcean spending below $10

DigitalOcean does **not** provide a true hard monthly spending cap for ordinary Droplets. Its billing alert sends email after actual usage crosses the selected threshold; it does not stop, resize, suspend or destroy resources. [DigitalOcean billing-alert documentation](https://docs.digitalocean.com/platform/billing/billing-alerts/).

For this deployment, the predictable base cost is $6/month before applicable taxes. A normal single Droplet does not autoscale. Autoscaling occurs only if an autoscale pool or another scalable product is deliberately created; AmneziaVPN does not create one.

## 1. Enable an early billing alert

1. In the DigitalOcean control panel, open **Billing** for the current team.
2. Find **Billing alerts**.
3. Click **Enable Alert**.
4. Set the alert to **$8.00**, leaving room before the desired $10 ceiling.
5. Confirm that the account email address is correct and monitored.

The $8 alert is an early warning—not an enforcement mechanism. It is based on charges already incurred, and projected bandwidth overages do not trigger it in advance.

## 2. Audit that only intended resources exist

Check the project and DigitalOcean product menus. The intended billable inventory is exactly:

```text
1 Basic Droplet: $6/month
```

Confirm all of the following:

- Exactly one Droplet exists, using the $6 Basic plan.
- Droplet backups are disabled.
- No paid snapshots are retained.
- No Volumes/block storage exist.
- No Load Balancers exist.
- No Managed Databases exist.
- No Kubernetes clusters exist.
- No App Platform applications exist.
- No Spaces object-storage buckets exist.
- No Droplet autoscale pools exist.
- No unassigned Reserved IPv4 addresses exist.

The DigitalOcean Cloud Firewall used by this guide is free. DigitalOcean Monitoring/Improved Metrics is also free and does not resize the server.

## 3. Watch the only variable cost: outbound transfer

The $6 Droplet includes 1,000 GiB of outbound transfer for a full billing cycle. Additional outbound transfer costs $0.01/GiB; inbound transfer is free. DigitalOcean's **Billing → Droplet Transfer (Bandwidth) Overview** shows current usage and a daily-updated monthly projection. [DigitalOcean bandwidth billing](https://docs.digitalocean.com/platform/billing/bandwidth/).

Check that projection weekly, especially after adding devices. For a small group, 1,000 GiB may be sufficient, but usage—not the number of saved profiles—determines transfer consumption. Several devices doing prolonged high-resolution streaming can consume it quickly.

Approximate overage examples:

```text
100 GiB over = $1
200 GiB over = $2
400 GiB over = $4
```

To preserve headroom below $10 before taxes, treat **800 GiB used** as a warning point and sharply reduce video/VPN usage if the projection approaches 1,000 GiB. There is no native DigitalOcean switch that automatically blocks transfer at the allowance.

## 4. Avoid actions that do not reduce billing

- Powering a Droplet off does not stop its base charge; destroy it to end billing permanently.
- Do not resize above the $6 plan unless intentionally accepting the higher monthly price.
- Do not enable backups merely as a test; weekly backups add 20% of the Droplet price and daily backups add 30% under the percentage plans.
- Do not create a replacement Droplet and leave the old one running beyond the short testing period.
- Do not assume a failed payment stops charges immediately; billing alerts and payment failures are not spending controls.

## 5. Strongest practical $10 policy

Use this operating rule:

```text
One $6 Droplet only
No backups, snapshots, volumes, Reserved IPs or additional products
$8 billing alert enabled
Transfer checked weekly
Investigate immediately if accrued charges exceed $8
```

This minimizes and monitors costs, but DigitalOcean cannot guarantee an absolute $10 invoice because it has no hard cap and applicable taxes or bandwidth already consumed can still raise the final amount.

---

# One-page rebuild checklist

```text
1. Generate a dedicated Ed25519 SSH key.

2. Create DigitalOcean Droplet:
   FRA1; Ubuntu 24.04 LTS x64; Basic Regular;
   1 vCPU/1 GiB/$6; public IPv4; SSH key auth.
   Explicitly change the preselected $4/512 MB plan to $6/1 GB.

3. Record IPv4 and SSH in as root with the key.

4. Update Ubuntu; install/enable unattended-upgrades.

5. Add 1 GiB swap.

6. Disable password/interactive SSH; retain root key login.
   `permitrootlogin without-password` or `prohibit-password` is correct.
   No output from `sshd -t` means syntax validation passed.
   Validate sshd and verify a second login before closing the first.

7. DigitalOcean firewall:
   inbound TCP 22 and UDP 585; outbound TCP/UDP/ICMP all.

8. Install latest stable desktop AmneziaVPN.

9. Add Self-hosted VPN using VPS IP, port 22 and root.
   Paste the complete private-key text—including BEGIN/END lines—into
   `Password or SSH private key`; do not enter the key's filesystem path.
   Clear the clipboard immediately after the connection succeeds.

10. Automatic install → AmneziaWG.

11. Verify AmneziaWG (not Legacy); set server UDP port 585.
    Leave generated J/S/H/I parameters unchanged.

12. Generate one separate native guest file per device, up to 10:
    user01-iphone.conf
    user02-iphone.conf
    ...
    user10-iphone.conf
    Never copy or share a profile between devices.

13. Install AmneziaWG on each iPhone and import only its matching file.
    Approve iOS VPN configuration.

14. Test independently on Wi-Fi and Oman mobile data:
    VPN off → Oman ISP IP
    VPN on  → German/DigitalOcean IP
    Test Safari, TikTok, latency, download and upload.

15. Delete loose profile files from phone Downloads/Recently Deleted.

16. Make an AmneziaVPN desktop backup.

17. Store encrypted copies of SSH key, Amnezia backup,
    every separate device profile, server details and this guide.

18. Cost control:
    Keep exactly one $6 Droplet; disable backups; retain no snapshots,
    volumes, autoscale pools or other paid resources; enable an $8 billing
    alert; check the Droplet transfer projection weekly.
```
