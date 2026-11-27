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
Starting the profile configuration
<img width="1182" height="498" alt="Screenshot 2026-11-26 at 10 11 40 PM" src="https://github.com/user-attachments/assets/207047ad-a128-4698-8ef9-22f4c6a2f145" />

<img width="834" height="485" alt="Screenshot 2026-11-26 at 10 12 18 PM" src="https://github.com/user-attachments/assets/d7f53f6b-08af-4870-9f0f-a436819a36bb" />

Allowing personalization to the PCS such as security and applications  

<img width="817" height="687" alt="Screenshot 2026-11-26 at 10 15 34 PM" src="https://github.com/user-attachments/assets/a1ef5974-1174-4a51-a823-2bd0665896b5" />

Adding any necessary scope tags

<img width="807" height="400" alt="Screenshot 2026-11-26 at 10 16 16 PM" src="https://github.com/user-attachments/assets/89fc899f-db43-49e0-bdac-5e7b3dc5b1bf" />

Selecting who or which device these configurations apply to 

<img width="1160" height="484" alt="Screenshot 2026-11-26 at 10 16 36 PM" src="https://github.com/user-attachments/assets/f7ebbd34-e170-49f9-97e2-acdc4d03c945" />

Finalization of what configurations were applied to the profile

<img width="739" height="698" alt="Screenshot 2026-11-26 at 10 16 55 PM" src="https://github.com/user-attachments/assets/6b39e33a-1d8c-41e2-ad7d-b863a6db886f" />

The applied configuration to the profile

<img width="965" height="298" alt="Screenshot 2026-11-26 at 10 17 26 PM" src="https://github.com/user-attachments/assets/0bd7778a-7919-429d-8ae4-09c0cb9370e5" />


# 03 Compliance Policies
Starting a compliance policy

<img width="844" height="445" alt="Screenshot 2026-11-26 at 9 42 53 PM" src="https://github.com/user-attachments/assets/4714bd42-d062-4371-b53b-796f72ebbdfd" />

Detailed Policies and Restrictions for the managed device

<img width="773" height="700" alt="Screenshot 2026-11-26 at 9 46 13 PM" src="https://github.com/user-attachments/assets/c82888ea-fbe0-4829-a981-67bfb77c3b5f" />

What happens to a device if it is non compliant

<img width="813" height="413" alt="Screenshot 2026-11-26 at 9 48 23 PM" src="https://github.com/user-attachments/assets/023be5f2-35d3-4e74-a1aa-c464fcf23197" />

Who or which devices will these policies be applied for

<img width="1148" height="515" alt="Screenshot 2026-11-26 at 9 49 34 PM" src="https://github.com/user-attachments/assets/379d9d34-0bf2-459a-accc-f3f269de9065" />

Brief summary of the selected policies

<img width="807" height="692" alt="Screenshot 2026-11-26 at 9 50 00 PM" src="https://github.com/user-attachments/assets/ee8b4109-5f5e-4941-af5f-532aa296f094" />

Finalization of the applied compliant policy

<img width="1121" height="514" alt="Screenshot 2026-11-26 at 9 50 53 PM" src="https://github.com/user-attachments/assets/8499ec62-3aa3-4a60-8477-94f86cd98157" />

# 04 Application Deployment
Deploying an application 

<img width="1134" height="394" alt="Screenshot 2026-11-26 at 10 47 46 PM" src="https://github.com/user-attachments/assets/bc3c2b74-e46f-43dd-a79a-f7af5fe867da" />
<img width="784" height="381" alt="Screenshot 2026-11-26 at 10 48 23 PM" src="https://github.com/user-attachments/assets/595f8240-83ca-41f6-a156-3571e968812a" />

Adding the application

<img width="853" height="640" alt="Screenshot 2026-11-26 at 10 49 07 PM" src="https://github.com/user-attachments/assets/150cca39-6d11-4179-bfdc-363c84dab9d1" />

Specifying the version and functionality of the application 

<img width="805" height="402" alt="Screenshot 2026-11-26 at 10 49 28 PM" src="https://github.com/user-attachments/assets/f5ac980a-1615-459a-83f6-41550817d122" />

Adding any assignments to who or which devices gets the following application

<img width="1027" height="664" alt="Screenshot 2026-11-26 at 10 49 47 PM" src="https://github.com/user-attachments/assets/b0c29817-9f4f-4166-a7e9-c30eaa0286fa" />

Finalization of the application 

<img width="746" height="676" alt="Screenshot 2026-11-26 at 10 50 01 PM" src="https://github.com/user-attachments/assets/868b0a73-8664-4e26-889f-ee4075434c05" />

The added application to Intune

<img width="1079" height="342" alt="Screenshot 2026-11-26 at 10 50 37 PM" src="https://github.com/user-attachments/assets/8ec1d04c-368c-4239-9973-bea99ef19a77" />


# 05 Endpoint Security 
Creating a security policy 

<img width="1203" height="624" alt="Screenshot 2026-11-26 at 10 32 59 PM" src="https://github.com/user-attachments/assets/fb6c0214-b416-46dd-9ddd-e6f56b3f9a23" />
<img width="1232" height="414" alt="Screenshot 2026-11-26 at 10 33 50 PM" src="https://github.com/user-attachments/assets/405189c2-1b99-4efb-912f-52cee3299ab1" />
<img width="881" height="384" alt="Screenshot 2026-11-26 at 10 34 23 PM" 
src="https://github.com/user-attachments/assets/3ce93295-b312-4900-960b-5a47ffba0f72" />

Allowing or blocking certain actions to safeguard the pc 

<img width="810" height="669" alt="Screenshot 2026-11-26 at 10 35 11 PM" src="https://github.com/user-attachments/assets/2a28d606-c323-4c0b-8433-99b1a90af010" />

Adding scope tags to the policy

<img width="789" height="452" alt="Screenshot 2026-11-26 at 10 35 19 PM" src="https://github.com/user-attachments/assets/ea0350ed-b6b0-4997-8087-a79ddf5a4005" />

Assigning the policy to who or which device the security endpoints will be applied to
<img width="1076" height="449" alt="Screenshot 2026-11-26 at 10 35 47 PM" src="https://github.com/user-attachments/assets/73929c33-27d9-4714-a77b-406e5731eafb" />

Finalization of the security policy that has been applied

<img width="1227" height="613" alt="Screenshot 2026-11-26 at 10 36 16 PM" src="https://github.com/user-attachments/assets/23aa6c74-2a3a-4776-9f4a-b2d29978fc55" />


# 06 Troubleshooting
1. 
