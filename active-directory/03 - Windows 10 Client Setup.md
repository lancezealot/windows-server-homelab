# Installing Windows 10 on Oracle VirtualBox

A step-by-step guide to creating and configuring a Windows 10 virtual machine (VM) in Oracle VirtualBox.

## Prerequisites
* **Host Hardware:** 64-bit processor with virtualization (`Intel VT-x` or `AMD-V`) enabled in BIOS/UEFI
* **Host Resources:** At least 8 GB RAM and 50 GB of free disk space
* **Software:**
  * [Oracle VM VirtualBox](https://www.virtualbox.org/) installed
  * [Windows 10 ISO File](https://microsoft.com) downloaded via Microsoft's Media Creation Tool

---

## Step 1: Create the Virtual Machine
1. Open **VirtualBox** and click **New**.
2. Configure the basic details:
   * **Name:** `Windows 10`
   * **Folder:** Choose your preferred storage directory (e.g., `D:\VirtualBox VMs`)
   * **ISO Image:** Leave blank for now (or select your ISO and check **Skip Unattended Installation**)
   * **Type:** `Microsoft Windows`
   * **Version:** `Windows 10 (64-bit)`
3. Click **Next**.

## Step 2: Allocate Hardware Resources
1. **Memory (RAM):** Assign at least **4096 MB (4 GB)**. Keep the slider in the green zone.
2. **Processors:** Assign at least **2 CPUs**.
3. **Virtual Hard Disk:**
   * Select **Create a Virtual Hard Disk Now**.
   * Set the size to at least **50 GB** (dynamically allocated).
   * Keep the file type as **VDI (VirtualBox Disk Image)**.
4. Click **Finish**.

## Step 3: Configure VM Settings & Mount ISO
1. Select your new VM and click **Settings**.
2. **Display:** Go to **Display > Screen** and set **Video Memory** to **128 MB** (or max).
3. **Storage:**
   * Go to **Storage** and click the **Empty** disc icon under *Controller: SATA*.
   * On the right, click the blue optical drive icon > **Choose a disk file...**
   * Select your downloaded `Windows10.iso` file.
4. **Network (Optional):** Under **Network**, leave **NAT** for basic internet access, or switch to **Bridged Adapter** if the VM needs its own IP on your local network.
5. Click **OK**.

## Step 4: Install Windows 10
1. Select the VM and click **Start**.
2. Follow the Windows Setup prompts:
   * Select your **Language**, **Time**, and **Keyboard** preferences.
   * Click **Install now**.
   * Click **I don't have a product key** (unless activating immediately) and pick your edition (e.g., Windows 10 Pro/Home).
   * Accept the license terms and select **Custom: Install Windows only (advanced)**.
   * Select the unallocated virtual drive and click **Next**.
3. Wait for the installation to finish and reboot automatically.
4. Complete the out-of-box setup (region, keyboard, local/Microsoft account, and privacy settings).

## Step 5: Install VirtualBox Guest Additions (Recommended)
1. Once logged into the Windows 10 desktop, click **Devices** in the top VirtualBox menu bar.
2. Select **Insert Guest Additions CD image...**
3. Open **File Explorer** inside the VM, go to **This PC**, and open the VirtualBox CD Drive.
4. Run `VBoxWindowsAdditions.exe`, follow the installer prompts, and **reboot** the VM.
5. *(Optional)* Enable **Shared Clipboard** and **Drag and Drop** (`Bidirectional`) under **Devices** in the top menu.

### 1. Connecting a Client Workstation (`PC01`)

1. Create a new Windows 10 VM (`Win10-PC01`) with **4 GB RAM**, **2 vCPUs**, **40 GB Storage**, and **Adapter 1** attached to **NAT** and **Adapter 2** for **Host-Only** .
2. After installing Windows 10, assign a static IP on `Host-Only`: 
   * **IP Address:** `192.168.56.20`
   * **Subnet Mask:** `255.255.255.0`
   * **Preferred DNS:** `192.168.56.2`
3. Join the domain via **Settings > System > About > Domain or workgroup** (or `sysdm.cpl`), enter `hiatus.local`, and authenticate with `unzwa\Administrator`.
