# VirtualBox Home Lab Setup: Windows Server 2025

A complete, isolated virtual home lab built in Oracle VirtualBox featuring **Windows Server 2025** as an Active Directory Domain Controller alongside a **Windows 11** client workstation.

---

## 1. Host Requirements & Downloads

Before creating your virtual machines (VMs), ensure your host computer meets these baseline specs:

* **Processor:** 64-bit x86 CPU with hardware virtualization enabled in BIOS (`VT-x` or `AMD-V`). *(Note: Apple Silicon M-series Macs are not natively supported for x64 Windows Server ISOs in VirtualBox).*
* **Memory:** At least **16 GB RAM** (to comfortably split memory between your host OS and VMs).
* **Storage:** **100+ GB** of free SSD space.

### Required Software & ISOs
* **Hypervisor:** [Oracle VirtualBox](https://virtualbox.org) + matching **VirtualBox Extension Pack**
* **Server OS:** [Windows Server 2025 180-Day Evaluation ISO](https://microsoft.com) (64-bit)
* **Client OS (Optional):** [Windows 11 Enterprise Evaluation ISO](https://microsoft.com)

---

## 2. Lab Architecture & Network Topology

To simulate an enterprise network safely without interfering with your home Wi-Fi or router, isolate the lab VMs on a VirtualBox **Internal Network**.

| VM Role | Hostname | OS | RAM | vCPUs | Storage | Network Adapters |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Domain Controller** | `DC01` | Windows Server 2025 | 4 GB–8 GB | 2 | 50 GB–60 GB | **Adapter 1:** Internal (`LabNet`)<br>**Adapter 2:** NAT *(Optional)* |
| **Client Workstation** | `PC01` | Windows 11 | 4 GB | 2 | 40 GB | **Adapter 1:** Internal (`LabNet`) |

### Network IP Addressing Plan (`LabNet`)
* **Subnet:** `192.168.10.0/24`
* **Domain Controller (`DC01`):** `192.168.10.1` (Static)
* **Preferred DNS:** `127.0.0.1` (on DC01) / `192.168.10.1` (on Clients)
* **Client DHCP Scope (Optional):** `192.168.10.50` – `192.168.10.150`

> **Why two adapters on `DC01`?** Putting **Adapter 1** on an `Internal Network` keeps your lab DNS and DHCP isolated from your home router. Adding **Adapter 2** as `NAT` gives the server internet access for Windows Updates and downloading tools.

---

## 3. Step-by-Step: Windows Server 2025 Setup

### Step 1: Create the Virtual Machine
1. Open VirtualBox and click **New**.
2. Set **Name** to `WinServer2025-DC01` and select your downloaded **Windows Server 2025 ISO**.
3. Verify the OS Type is **Microsoft Windows** and Version is **Windows Server 2025 (64-bit)**.
4. **Crucial:** Check **Skip Unattended Installation** so you can manually choose the Desktop Experience edition during setup.

### Step 2: Allocate Hardware & Storage
1. Set **Base Memory** to `4096 MB` (4 GB) minimum, or `8192 MB` (8 GB) if your host has 32 GB+ RAM.
2. Assign **2 CPUs** and ensure **Enable EFI** is checked.
3. Create a virtual hard disk of **50 GB to 60 GB** (dynamically allocated).

### Step 3: Configure Virtual Networking
1. Select `WinServer2025-DC01` and go to **Settings > Network**.
2. On **Adapter 1**, change *Attached to* from `NAT` to **Internal Network** and name it `LabNet`.
3. *(Optional)* Go to **Adapter 2**, check **Enable Network Adapter**, and set *Attached to* to **NAT**.

### Step 4: Install Windows Server 2025
1. Click **Start** to boot the VM and press any key when prompted to boot from CD/DVD.
2. Select your language/keyboard preferences and click **Install now**.
3. Select **Windows Server 2025 Standard Evaluation (Desktop Experience)** (or Datacenter Desktop Experience). *(Avoid the non-Desktop Experience option unless you want a command-line-only Core installation).*
4. Accept the license terms and select **Custom: Install Windows only**.
5. Select your unallocated virtual disk and click **Next**.
6. After installation and reboot, set a strong **Administrator** password.

### Step 5: Post-Install Optimization
1. Send `Ctrl+Alt+Del` via the top VirtualBox menu: **Input > Keyboard > Insert Ctrl-Alt-Del** and log in.
2. Install Guest Additions for full-screen resolution, seamless mouse integration, and shared clipboard:
   * Click **Devices > Insert Guest Additions CD Image** in the VirtualBox menu.
   * Open **File Explorer** inside the VM, navigate to the CD drive, run `VBoxWindowsAdditions-amd64.exe`, and reboot.

---

## 4. Core Domain Configuration (`DC01`)

Once logged into the Windows Server 2025 desktop, complete these foundational steps:

### 1. Rename the Server
1. Open **Server Manager > Local Server**.
2. Click the current **Computer name**, click **Change**, rename it to `DC01`, and reboot.

### 2. Configure Static IP (`LabNet`)
Run the following in an elevated **PowerShell** window (verify your internal adapter name first using `Get-NetAdapter`):

```powershell
# Identify the internal network adapter (usually Ethernet)
Get-NetAdapter

# Assign Static IP and Loopback DNS (adjust InterfaceAlias if needed)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.1 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
```

### 3. Install Active Directory & DNS
1. Open **Server Manager > Manage > Add Roles and Features**.
2. Select **Role-based or feature-based installation** and select `DC01`.
3. Check **Active Directory Domain Services** and **DNS Server** (accept default feature prompts).
4. Complete the installation, then click the **yellow warning flag** in Server Manager and select **Promote this server to a domain controller**.
5. Choose **Add a new forest**, enter a root domain name (e.g., `homelab.local`), set a DSRM password, and complete the promotion wizard (the server will reboot automatically).

### 4. Take a Clean Baseline Snapshot
1. Shut down or leave `DC01` running in a clean state.
2. In VirtualBox Manager, select the VM, click **Snapshots > Take**, and name it `Clean DC01 Baseline`.

---

## 5. Connecting a Client Workstation (`PC01`)

1. Create a new Windows 11 VM (`Win11-PC01`) with **4 GB RAM**, **2 vCPUs**, **40 GB Storage**, and **Adapter 1** attached to **Internal Network (`LabNet`)**.
2. After installing Windows 11, assign a static IP on `LabNet` (or configure DHCP on `DC01`):
   * **IP Address:** `192.168.10.10`
   * **Subnet Mask:** `255.255.255.0`
   * **Preferred DNS:** `192.168.10.1`
3. Join the domain via **Settings > System > About > Domain or workgroup** (or `sysdm.cpl`), enter `homelab.local`, and authenticate with `HOMELAB\Administrator`.
