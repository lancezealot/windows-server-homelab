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
