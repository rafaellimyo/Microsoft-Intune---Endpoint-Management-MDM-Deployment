# Microsoft-Intune---Endpoint-Management-MDM-Deployment# 

<h1 align="center">

<h1 align="center">

<img width="760" height="431" alt="13-132814_active-directory-logo-hd-png-download" src="https://github.com/user-attachments/assets/1dfbc9c3-1d0e-436c-9908-2786f2b970b8" />


</h1>

## 
This tutorial outlines the demostration of giving admin permissions and password configurations through Active Directory

# Environments and Technologies Used
- Active Directory Domain Services
- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Windows 10 Professional x64 22H2 (Client)
- Windows Server 2022 Datacenter: Azure Edition (Domain Controller)
- Windows Powershell

# Installing Active Directory through Server Manager
1. Open the domain controller and click the bottom left corner of the screen of the windows icon
2. Hover to where it says `Server Manager`
3. Click where it says `Add roles and features`

<img width="2152" height="583" alt="Screenshot 2025-10-28 222349" src="https://github.com/user-attachments/assets/c4cab583-944a-40af-83d2-6827f765fb04" />

4. Press Next through the following:
   - Before you Begin
   - Installation Types: Role Based or Feature Installation
   - Server Selection: Select a server type from the Server Pool -> The domain controller
     
<img width="1875" height="1243" alt="Screenshot 2025-10-22 110227" src="https://github.com/user-attachments/assets/8d1ba1a6-e166-424c-8966-b1dad7c28293" />

5. Under the roles, click the `Active Directory and Domain Services` box, click `Add feature`
6. Press next through features and AD DS
7. Check the box that says 'Restart the destination server if required'
8. Click on `Install` when you are on the confirmation page

</h1>

# Assigning Domain admin permissions to individuals
1. Click the windows icon and find the 'Windows Administrative Tools,' click the dropdown and find 'Active Directory Users and Computers'
<img width="2163" height="1299" alt="Screenshot 2025-10-29 084151" src="https://github.com/user-attachments/assets/af52b478-9522-440e-b044-d3ee83b591ee" />


2. Click the 'mydomain.com,' to enable the dropdown folders.
Right click to where it says `New` -> `Organizational Unit` -> Create a  folder called '_Admins' 
   
   <img width="2328" height="1349" alt="Screenshot 2025-10-29 084627" src="https://github.com/user-attachments/assets/996b0de8-f91b-4a3c-91cb-40aad048fca0" />

3. In the '_Admins' folder right click to where it says `New' -> 'User'
   <img width="1930" height="1228" alt="Screenshot 2025-10-22 112707" src="https://github.com/user-attachments/assets/ab67731f-1df9-4aae-95ae-ea1c9f1d017c" />

4. Create the user with the following:

   - First name
   - Last name
   - User logon name (this is important to remember because you need to relogin with this credential for admin permissions)

   <img width="1929" height="1226" alt="Screenshot 2025-10-22 112754" src="https://github.com/user-attachments/assets/16bcf6b1-8961-4ff7-83f7-62518b463eaa" />

   - Password
   - Confirm Password

 
6. Right click on the individual you have selected for admim and select
   `Properties` -> `Member Of`-> `Add...`
   
7. Enter 'Domain Admins' in the object names box, select `OK` and then `Apply`

<img width="869" height="788" alt="Screenshot 2025-10-22 112432" src="https://github.com/user-attachments/assets/618ce5fd-c8e3-48ab-b19f-6a7bc002495a" />

### Creating random users within Powershell so that we could configure anybody's password within our employees

<img width="2054" height="1383" alt="Screenshot 2025-10-22 115615" src="https://github.com/user-attachments/assets/96bce930-68a1-440f-a35d-7e4156d11e5a" />

Once generated we will be using 'bat.fimo' as an example to configure their password settings

<img width="1929" height="1274" alt="Screenshot 2025-10-22 120155" src="https://github.com/user-attachments/assets/e6a0de87-e830-4536-903c-f6840f5c338b" />

# Configuring password managements through Group Policy Management
1. On your domain controller, click the windows icon -> `Run` and type in 'gpmc.msc'

   <img width="471" height="239" alt="Screenshot 2025-10-29 092341" src="https://github.com/user-attachments/assets/59058f69-33bf-490c-87f8-9de5eb47776b" />

2. Edit the Group Policy Object (GPO)
   Right click 'Edit' for the 'Default Domain Policy' 
   <img width="1603" height="1076" alt="Screenshot 2025-10-22 121234" src="https://github.com/user-attachments/assets/db95da2e-be04-4cdf-8556-3044e2af5aec" />

3. Navigate to the Account Lockout Policy Settings
   
   <img width="1596" height="1080" alt="Screenshot 2025-10-22 121710" src="https://github.com/user-attachments/assets/f211ec56-a5e6-45d4-9a63-fc60758b3715" />
`Computer Configuration` > `Policies` > `Window Settings` > `Security Settings` > `Account Policies` > `Account Lockout Policy`

   <img width="1934" height="1264" alt="Screenshot 2025-10-22 122016" src="https://github.com/user-attachments/assets/ec83ef43-57c7-4f45-8167-6b55d81265b5" />

4. Configure any Lockout policy with the following:
   - Account Lockout Duration (The time in minutes that an account remains locked before it is automatically unlocked.)
   - Account Lockout Threshold (The number of failed logon attemots that will trigger an account lockout.)
   - Reset Account Lockout Counter After (The time in minutes after which the failed logon attempts counter is reset to 0, assuming there are no additional failed logon attempts. 

# Viewing account login attempts
1. In the domain controller, type in 'eventvwr.msc' and click 'Run as administrator' 

<img width="2043" height="1151" alt="Screenshot 2025-10-22 124021" src="https://github.com/user-attachments/assets/6782eb8f-2c3d-46ff-93b3-a16e9e3679fa" />
