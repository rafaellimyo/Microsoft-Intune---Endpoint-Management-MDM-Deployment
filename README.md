# Microsoft-Intune-Endpoint-Management-MDM-Deployment # 

<h1 align="center">

<h1 align="center">

<img width="500" height="300" alt="Microsoft-intune svg" src="https://github.com/user-attachments/assets/f2272981-e06b-44a6-b3d2-d0a8d7770579" 
/>


</h1>

## 
This tutorial outlines the demostration of giving admin permissions and password configurations through Active Directory

# Environments and Technologies Used
- Windows 11 laptop
- IOS Tablet
- Micosoft Intune
- Microsoft 365
- Intune Admin Center, Microsoft 365 Admin Center

# KEY Concepts 

-01 Device Enrollment
-02 Profile Configurations
-03 Compliance Policies
-04 Application Deployment
-05 Endpoint Security
-06 Troubleshooting

# 01 Device Enrollment
In the example below, we are enrolling Togi's Windows PC to Intune and Entra

<img width="1082" height="449" alt="Screenshot 2026-11-26 at 8 17 09 PM" src="https://github.com/user-attachments/assets/386e7750-2de9-454a-9dbf-20d15e5cb69e" />

- Go to bottom where it has the window icon or it says "Start"
- Click on your profile name and select 'Manage my account'
- Scroll down and click where it says 'Access work or school'
- Find where it says 'Add a work or school account' and click 'Connect'

<img width="796" height="581" alt="Screenshot 2026-11-26 at 8 36 41 PM" src="https://github.com/user-attachments/assets/fef80c10-59c2-4aab-8dfa-05b322536364" />

You can verify that the account was enrolled into Entra in 'Devices'

<img width="1156" height="398" alt="Screenshot 2026-11-26 at 8 42 27 PM" src="https://github.com/user-attachments/assets/06894844-fb58-4b9a-986d-7a8ffeba1cce" />


</h1>

# 02 Profile Configuration 
1. Click the windows icon and find the 'Windows Administrative Tools,' click the dropdown and find 'Active Directory Users and Computers'
<img width="2163" height="1299" alt="Screenshot 2025-10-29 084151" src="https://github.com/user-attachments/assets/af52b478-9522-440e-b044-d3ee83b591ee" />



4. Create the user with the following:

   - First name
   - Last name
   - User logon name (this is important to remember because you need to relogin with this credential for admin permissions)

   <img width="1929" height="1226" alt="Screenshot 2025-10-22 112754" src="https://github.com/user-attachments/assets/16bcf6b1-8961-4ff7-83f7-62518b463eaa" />

   - Password
   - Confirm Password

# 03 Application Deployment 

<img width="2054" height="1383" alt="Screenshot 2025-10-22 115615" src="https://github.com/user-attachments/assets/96bce930-68a1-440f-a35d-7e4156d11e5a" />

Once generated we will be using 'bat.fimo' as an example to configure their password settings

# 05 Endpoint Security 
1. On your domain controller, click the windows icon -> `Run` and type in 'gpmc.msc'


   
   <img width="1596" height="1080" alt="Screenshot 2025-10-22 121710" src="https://github.com/user-attachments/assets/f211ec56-a5e6-45d4-9a63-fc60758b3715" />
`Computer Configuration` > `Policies` > `Window Settings` > `Security Settings` > `Account Policies` > `Account Lockout Policy`

   <img width="1934" height="1264" alt="Screenshot 2025-10-22 122016" src="https://github.com/user-attachments/assets/ec83ef43-57c7-4f45-8167-6b55d81265b5" />

# 06 Troubleshooting
1. 
