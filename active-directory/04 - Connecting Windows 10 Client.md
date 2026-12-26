### Step 1. Connecting a Client Workstation (`Windows10`)

1. Create a new Windows 10 VM (`Windows10`) with **4 GB RAM**, **2 vCPUs**, **40 GB Storage**, and **Adapter 1** attached to **NAT** and **Adapter 2** for **Host-Only** .
2. After installing Windows 10, assign a static IP on `Host-Only`: 
   * **IP Address:** `192.168.56.20`
   * **Subnet Mask:** `255.255.255.0`
   * **Preferred DNS:** `192.168.56.2`
3. Join the domain via **Settings > System > About > Rename this PC (Advanced) > Click Change > Click Member Of > Select Domain** (or `sysdm.cpl`), enter `hiatus.local`, and authenticate with `unzwa\Administrator` using the domain admin account you made.

`Note: Once the hiatus.local domain join is confirmed, move the Windows 10 machine into the USA > Computer OU and add a brief description.`
