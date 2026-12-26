# VirtualBox Home Lab Setup: Windows Server 2025

A complete, isolated virtual home lab built in Oracle VirtualBox featuring **Windows Server 2025** as an Active Directory Domain Controller alongside a **Windows 10** client workstation.

---

## 1. Host Requirements & Downloads

Before creating your virtual machines (VMs), ensure your host computer meets these baseline specs:

* **Processor:** 64-bit x86 CPU with hardware virtualization enabled in BIOS (`VT-x` or `AMD-V`). *(Note: Apple Silicon M-series Macs are not natively supported for x64 Windows Server ISOs in VirtualBox).*
* **Memory:** At least **16 GB RAM** (to comfortably split memory between your host OS and VMs).
* **Storage:** **100+ GB** of free SSD space.

### Required Software & ISOs
* **Hypervisor:** [Oracle VirtualBox](https://virtualbox.org) + matching **VirtualBox Extension Pack**
* **Server OS:** [Windows Server 2025 180-Day Evaluation ISO](https://microsoft.com) (64-bit)
* **Client OS (Optional):** [Windows 10 Enterprise Evaluation ISO](https://microsoft.com)

---

## 2. Lab Architecture & Network Topology

To simulate an enterprise network safely without interfering with your home Wi-Fi or router, isolate the lab VMs on a VirtualBox **Internal Network**.

| VM Role | Hostname | OS | RAM | vCPUs | Storage | Network Adapters |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Domain Controller** | `DC01` | Windows Server 2025 | 4 GB–8 GB | 2 | 50 GB–60 GB | **Adapter 1:** NAT <br>**Adapter 2:** Host-Only |
| **Client Workstation** | `Windows10` | Windows 10 | 4 GB | 2 | 40 GB | **Adapter 1:** NAT <br>**Adapter 2:** Host-Only |

### Network IP Addressing Plan (`LabNet`)
* **Subnet:** `192.168.56.0/24`
* **Domain Controller (`DC01`):** `192.168.56.2` (Static)
* **Preferred DNS:** `127.0.0.1` (on DC01) / `192.168.56.2` (on Clients)
* **Client DHCP Scope (Optional):** `192.168.56.50` – `192.168.56.150`

> **Why two adapters on `DC01`?** Putting **Adapter 1** as `NAT` gives the server internet access for Windows Updates and downloading tools. Adding **Adapter 2** on an `Host Only` creates a private, isolated virtual network strictly between your host computer and its guest virtual machines (VMs).

---

## 3. Step-by-Step: Windows Server 2025 Setup

### Step 1: Create the Virtual Machine
1. Open VirtualBox and click **New**.
2. Set **Name** to `DC01` and select your downloaded **Windows Server 2025 ISO**.
3. Verify the OS Type is **Microsoft Windows** and Version is **Windows Server 2025 (64-bit)**.
4. **Crucial:** Check **Skip Unattended Installation** so you can manually choose the Desktop Experience edition during setup.

### Step 2: Allocate Hardware & Storage
1. Set **Base Memory** to `4096 MB` (4 GB) minimum, or `8192 MB` (8 GB) if your host has 32 GB+ RAM.
2. Assign **2 CPUs** and ensure **Enable EFI** is checked.
3. Create a virtual hard disk of **30 GB to 60 GB** (dynamically allocated).

### Step 3: Configure Virtual Networking
1. Select `DC01` and go to **Settings > Network**.
2. On **Adapter 1**, use **NAT**.
3. Go to **Adapter 2**, and select **Host-Only**. 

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

### 2. Configure Windows Update
1. Search for windows update and install all necessary updates.

### 3. Enable Remote Management
1. Open **Server Manager > Local Server**, look for **Remote Management** and turn it **Enabled**.

### 4. Configure Static IP (`Host-Only`)

1. Open **Settings > Network & Internet > Select Adapter2** and changed it to static using below :

``` 
     • IP Address: 192.168.56.2
     • Subnet Mask: 255.255.255.0
     • Default Gateway: (Leave blank) — Leaving this empty prevents Windows from trying to route internet traffic through the isolated Host-Only network.
     • Preferred DNS Server: 192.168.56.2 (or 127.0.0.1) — Pointing the server to itself ensures Active Directory and local DNS resolution work properly.
```

2. Run the following in an elevated **PowerShell** window (verify your internal adapter name first using `Get-NetAdapter`):

```powershell
# Identify the internal network adapter (usually Ethernet)
Get-NetAdapter

# Assign Static IP and Loopback DNS (adjust InterfaceAlias if needed)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.56.2 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
```
