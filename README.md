# Proxmox VE Setup on a Dell Precision T5820

A record of how Proxmox VE was set up as a home virtualization server, from the BIOS to the first virtual machine.

> **Result:** Proxmox VE 9.2 installed and updated, the host configuration backed up, and one Ubuntu Server VM running with SSH, snapshot and rollback tested.

IP addresses and usernames shown here are examples.

## Contents

1. [Hardware and tools](#1-hardware-and-tools)
2. [Network plan](#2-network-plan)
3. [BIOS settings](#3-bios-settings)
4. [Installer USB](#4-installer-usb)
5. [Proxmox installation](#5-proxmox-installation)
6. [Repositories and updates](#6-repositories-and-updates)
7. [Storage layout](#7-storage-layout)
8. [Host configuration backup](#8-host-configuration-backup)
9. [First virtual machine](#9-first-virtual-machine)
10. [Snapshot and rollback](#10-snapshot-and-rollback)

## 1. Hardware and tools

| Component | Detail |
|-----------|--------|
| Machine | Dell Precision T5820 |
| BIOS version | 2.51.1 |
| CPU | Intel Xeon W-2175 (14 cores, 28 threads) |
| Memory | 128 GB (2 x 64 GB) DDR4 ECC |
| Storage | 2 TB NVMe on a PCIe M.2 adapter card, used as the boot drive |
| Graphics | EVGA GTX 1070 FTW (display output only) |
| Network | Onboard 1 GbE, wired |
| Software | Proxmox VE 9.2 |
| Other | USB drive, balenaEtcher, Windows PC |

## 2. Network plan

| Item | Example |
|------|---------|
| Router (gateway) | `192.168.1.1` |
| Router's automatic (DHCP) range | ends at `192.168.1.200` |
| Proxmox server | `192.168.1.210` |
| DNS server | `1.1.1.1` |

The router's DHCP range originally covered almost every address, so it was shortened to end at `.200`. This left the addresses above it free for fixed use, and one of them was given to Proxmox.

> **Watch out**
> - The server's IP and the gateway must be in the **same subnet**. On a Windows PC, `ipconfig` shows the real gateway.
> - A fixed IP should be **outside the DHCP range**, or another device may receive the same address.

## 3. BIOS settings

The BIOS was opened with **F2** at startup.

| Setting | Value |
|---------|-------|
| Boot list option | UEFI |
| Secure Boot | Disabled |
| SATA Operation | AHCI |
| Virtualization | Enabled |
| VT for Direct I/O (VT-d) | Enabled |
| Hyper-Threading, SpeedStep, TurboBoost | Enabled |
| Intel VMD Technology | Disabled (previously Auto) |
| AC Recovery | Power Off (can be set to Power On later) |

VMD was disabled before installing as a precaution, because it can hide an NVMe drive from the installer and NVMe RAID is not used here. The installation was not tested with it enabled.

> **Watch out:** changing VMD on a machine that already has an operating system can stop it from booting.

## 4. Installer USB

`proxmox-ve_9.2-1.iso` was downloaded from [proxmox.com/downloads](https://www.proxmox.com/en/downloads). Its SHA256 checksum was compared with the value on the download page:

```powershell
Get-FileHash .\proxmox-ve_9.2-1.iso -Algorithm SHA256
```

The ISO was then written to a USB drive with balenaEtcher.

> **Watch out:** writing the ISO erases the USB drive.

## 5. Proxmox installation

The machine was booted with **F12** from the USB drive, and the graphical installer was used.

- **Target disk:** the NVMe drive
- **Filesystem:** ext4
- **Password and email:** set during installation
- **Network:**

| Field | Example |
|-------|---------|
| Hostname (FQDN) | `pve01.home.lan` |
| IP address | `192.168.1.210/24` |
| Gateway | `192.168.1.1` |
| DNS server | `1.1.1.1` |

After the reboot, the USB drive was removed and the web interface was opened from the PC at `https://192.168.1.210:8006`, logging in as `root`. A certificate warning is expected.

**Why ext4:** there is a single disk. ext4 is simple and light, and VM snapshots still work. ZFS makes more sense with several disks.

> **Watch out:** the installer erases the whole target disk.

## 6. Repositories and updates

A new installation points at the paid Enterprise repositories, so package updates fail without a subscription. This was changed under **pve01 -> Updates -> Repositories**:

1. Both `enterprise` entries (Proxmox and Ceph) were disabled.
2. The **No-Subscription** repository was added.
3. Under **Updates**, **Refresh** and then **Upgrade** were run, followed by a reboot.

The version was then checked with `pveversion` in **Shell**.

> **Watch out**
> - The **Add** list also has several Ceph entries. The one needed is the plain **No-Subscription**.
> - This repository is fine for a homelab but is not recommended for production.
> - A "No valid subscription" popup still appears at login. It is harmless.

## 7. Storage layout

| Storage | Size | Holds |
|---------|------|-------|
| `local` | about 96 GB | ISO images, templates, backups |
| `local-lvm` | about 1.7 TB | VM and container disks |

> **Watch out**
> - `local` is small and shared with Proxmox itself, so ISO images can fill it.
> - `local-lvm` can promise VMs more space than really exists. If it fills up, VMs can be corrupted.

## 8. Host configuration backup

The following was run in **Shell** on the server:

```bash
mkdir -p /root/backups
```

```bash
tar czf /root/backups/pve-config-$(date +%F).tar.gz /etc/pve /etc/network/interfaces /etc/hosts /etc/hostname /etc/fstab /etc/apt/sources.list.d /etc/ssh/sshd_config /var/lib/pve-cluster/config.db
```

The archive was then copied to the PC with PowerShell:

```powershell
mkdir "$HOME\pve-backups" -Force
```

```powershell
scp "root@192.168.1.210:/root/backups/*" "$HOME\pve-backups\"
```

> **Watch out**
> - The archive contains **secrets** and should never be uploaded anywhere public.
> - It does not include VM disks.
> - The archive only reflects the moment it was made, so a new one is needed after changes such as adding a VM.
> - A full restore from this archive has not been tested.

After the first VM was created, a new archive was made and checked on the PC with `tar -tzf`. It opened without errors and contained the network, repository and SSH settings, the configuration database, and the VM's settings file (`etc/pve/nodes/pve01/qemu-server/100.conf`).

## 9. First virtual machine

A small Ubuntu Server VM was created to confirm that everything worked.

### ISO

Under **local -> ISO Images -> Download from URL**, the link for `ubuntu-26.04.1-live-server-amd64.iso` was added, with **SHA-256** selected and only the checksum value pasted.

### VM settings

| Tab | Setting |
|-----|---------|
| General | VM ID `100`, name `test-ubuntu01` |
| OS | ISO `ubuntu-26.04.1-live-server-amd64.iso` from `local`, type Linux |
| System | Machine `q35`, **Qemu Agent** ticked |
| Disks | `VirtIO SCSI single`, 32 GiB on `local-lvm`, **Discard** ticked |
| CPU | 2 cores, type `host` |
| Memory | 4096 MiB |
| Network | `vmbr0`, model VirtIO |

> **Watch out:** `vmbr0` puts the VM directly on the home network, so it is not the place for anything untrusted or deliberately vulnerable.

### Ubuntu installation

- **Storage:** by default `/` received only half the disk. `ubuntu-lv` (not `ubuntu-vg`) was edited and set to the maximum size.
- **Profile:** the username and password entered here are the only login. There is no default one.
- **SSH:** **Install OpenSSH server** was ticked.

At the end, **Hardware -> CD/DVD Drive** was set to **Do not use any media**, and **Enter** was pressed.

### After installation

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo apt install -y qemu-guest-agent
```

```bash
sudo systemctl start qemu-guest-agent
```

The VM's **Summary** page then showed its IP address, and SSH from the PC worked:

```powershell
ssh youruser@192.168.1.110
```

## 10. Snapshot and rollback

A snapshot named `fresh-install` was taken under **Snapshots -> Take Snapshot**, with **Include RAM** unticked. To test it, a file was created in the VM and the VM was rolled back. The file was gone.

> **Watch out**
> - Rollback **discards everything** changed since the snapshot.
> - A snapshot is **not a backup**. It lives on the same disk as the VM.
