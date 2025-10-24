# Network Administration – Lab 1



### Installation and Discovery of the Proxmox Hypervisor

**Students:** Theo Mertens, Barish Oczelik, Liam Gérard, Edward Gay
using ai for markdown formatting

---

## 1. Introduction

This first lab consists of discovering and installing **Proxmox VE**, an open-source hypervisor based on **KVM** and **Debian**, allowing the management of virtual machines and virtual networks.  
This practical exercise serves as the foundation for gradually building a complete infrastructure including a **pfSense firewall**, two **hypervisors interconnected via SAN**, and several virtual machines (domain controller, Windows client, etc.).

---

## 2. Current Infrastructure

### Network View

<img width="904" height="632" alt="image" src="https://github.com/user-attachments/assets/01cbd425-aaea-46d2-9436-cb4f93d20aab" />

Legend:

Fwnu0001: first firewall, protects the internet connection from the internal network
hyp-01: Physical host containing the entire virtualized infrastructure.
stuWan: Intermediate WAN network used for secure communication through the firewall.
fwns1601: Secondary firewall securing the network segment for virtual machines and management.
stuVmNet: Network segment dedicated to virtual machines.
stuMgm: Management network used for administrative operations.
jmps1601: Jump Server providing secure remote administration of the infrastructure.(the blue device)
hyps1601: Hypervisor hosting virtual machines. 
VM: Virtual machines deployed on the hypervisor and connected to the stuVmNet network.

### Addressing Plan

| Interface / VM        | Role             | IP Address       | VLAN / Network | Gateway        | DNS           |
| ---------------------- | ---------------- | ---------------- | --------------- | --------------- | -------------- |
| pfSense WAN            | Internet access  | 172.31.90.16/24  | stuWan          | 172.31.90.254   | 172.31.90.254  |
| pfSense LAN (MGM)      | Management       | 172.31.80.216/24 | stuMgm          | -               | -              |
| pfSense OPT1 (VMNet)   | VM network       | 10.2.0.254/24   | VLAN GID16      | -               | -              |
| Proxmox VE             | Hypervisor       | 172.31.80.216/24  | stuMgm          | 172.31.80.254   | 172.31.80.254  |
| VLAN GID16              | VM subnet        | 10.2.0.0/24     | VLAN GID16       | 10.2.0.254     | 8.8.8.8        |

---

## 3. Installation and Configuration

### Step 1 – Download pfSense

1. Go to [https://hyp-01.lab.ephec-ti.be/](https://hyp-01.lab.ephec-ti.be) using:
   - **Username:** `stu16`
   - **Password:** `Test1234!`
2. Start the VM `fwns1601`.
3. Identify MAC addresses to match interfaces (`stuWan`, `stuMgm`, `stuVmNet`).
4. Download and install **pfSense CE** with the following configuration:
   - **WAN →** interface linked to stuWan: `172.31.90.16/24`
   - **LAN →** interface linked to stuMgm: `172.31.80.216/24`
   - **OPT1 →** interface linked to stuVmNet
   - **Gateway and DNS:** `172.31.90.254`
5. Once installation is complete:
   - Rename LAN → MGM and OPT1 → VMNet
   - Disable DHCP on all interfaces

---

### Step 2 – Network Configuration and VLAN Setup on pfSense

1. Create a new **VLAN interface**:
   - **Tag:** `GID16`
   - **Parent interface:** `VMNet`
2. Enable the corresponding interface (OPT2):
   - **IP address:** `10.2.0.254/24`
3. Under **Firewall → Rules**, add an allow any/any rule on the VLAN interface.
4. Under **Services → DHCP Server**, enable DHCP on OPT2:
   - **Range:** `10.2.0.100 → 10.2.0.200`
5. Verify connectivity:
   - Ping `www.google.com` from Proxmox (internet connectivity)
   - Access pfSense GUI from the Jump Server via `172.31.80.216`
<img width="517" height="295" alt="image" src="https://github.com/user-attachments/assets/ac2023de-8f4a-4c01-b5f6-d28a5e6af11e" />


---

### Step 3 – Installing Proxmox VE

1. From the portal, start the VM `hyp4163`.
<img width="500" height="250" alt="explication" src="https://github.com/user-attachments/assets/22f32705-dfde-42bc-aaa2-162b8298fa6d" />

2. Install Proxmox VE with the graphical installer:
   - **Disk:** 8 GB  
   - **IP address:** `172.31.80.2/24`  
   - **Gateway/DNS:** `172.31.80.254`  
   - **FQDN:** `hypXX01.lab.ephec-ti.be`
3. Connect to the Proxmox GUI:  
   `https://172.31.80.216:8006`

---

### Step 4 – Network Configuration in Proxmox

1. Create a **Linux Bridge** named `vmnets`:
   - No IP address
   - VLAN aware: enabled
   - Linked interface: `stuVmNet`
2. Apply the changes.
3. Create a ZFS volume in RAID 1 (mirror) using the two disks.
4. Download a Debian NetInstall ISO:  
   [https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso)

---

### Step 5 – VLAN Connectivity Verification

1. Create a VLAN interface in Proxmox:
   - **Name:** `vmnets.20`
   - **IP address:** `10.2.0.253/24`
2. Test connectivity:
   - `ping 10.2.0.254` (pfSense)
   - If successful → VLAN operational.

---

### Step 6 – Deploying a Debian VM

1. Create a new virtual machine:
   - **ISO:** Debian NetInstall (downloaded previously)
   - **Disk:** 8 GB, VirtIO type
   - **Network:** `vmnets`, VLAN tag = 20
2. Install Debian normally.
3. Verify:
   - Internet access works (`ping 8.8.8.8`)

---

## 4. Final Validation

- pfSense installed and configured (3 functional interfaces)  
- VLAN 20 operational  
- Proxmox VE accessible through GUI  
- First Debian VM deployed and connected to the Internet
