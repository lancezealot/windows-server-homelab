<h1>Active Directory: Users, Groups, Policies</h1>
Let's start configuring some users, groups, organizational units, policies, etc. Once back inside of Server Manager, click on Tools > Active Directory Users and Computers. 

### Step 1: Create new **Organizational Units (OUs)** to organize users and groups:
 Go to **Tools > Active Directory Users and Computers (ADUC)**.
  1. Right-click on the domain name and select **New > Organizational Unit**.
  2. Name the OU (e.g., "Users", "Groups", "Admins"). We'll name it as **USA**.
  3. Click **OK**.
  4. Create a subOU under **USA** name it as **User**.
  5. Create a subOU under **USA** name it as **Computer**.
  6. Create a OU again under **User**, named it as **IT**,**HR**,**Accounting**.
     
### Step 2: Create a Domain Admin Account:
  1. Navigate to the **IT** OU.
  2. Right-click, select **New > User**.
  3. Fill in the user details and set a password.
  4. Click **Next**, then **Finish**.
  5. Double click the added new user and select **Member Of** tab add it **Domain Admins** group.

 ### Step 3: Create a Normal User:
  1. Navigate to the **HR** OU.
  2. Right-click, select **New > User**.
  3. Fill in the user details and set a password.
  4. Click **Next**, then **Finish**.
    

