<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Configuring-GPO and unlocking users accounts/resetting passwords (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: Configuring GPO and unlocking accounts/resetting passwords](https://youtu.be/upANjNla83g)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- Powershell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)

## Step 1: Logging in to our DC-1 (Domain Controller) Virtual Machine

**Log into your domain controller as Jane Admin.**


<img width="970" height="652" alt="Screenshot 2025-09-12 124834" src="https://github.com/user-attachments/assets/268c2e01-3f5e-4168-aba4-0c8947a8c9a6" />



<p>


## Step 2: Access run in Search menu

**We're going to Configure the GPO by accessing Group Policy Management through run.**

- Go to the search bar menu at the bottom left of the screen.
- Type in run.
- You're going to type in gpmc.msc
- You will now open up Group Policy Management.

<img width="395" height="200" alt="image" src="https://github.com/user-attachments/assets/ed464ade-7308-4079-b8b1-e3181b00a392"/>


<img width="753" height="523" alt="image" src="https://github.com/user-attachments/assets/9c59d6ed-3ce0-44ed-aa9a-008922e73421" />







<p>


## Step 3: Configuring the Account Lockout Policy

**Inside Group Policy Management, we're going to edit our domain (mydomain.com) .**

- You're going to hit the Domains folder dropdown.
- Hit mydomain.com drop down
- Click on Default Domain Policy > Right click > Edit. 
- This now opens up Group Policy Management Editor.

<img width="753" height="523" alt="Screenshot 2025-09-12 125741" src="https://github.com/user-attachments/assets/03fc7356-53e3-4ba1-8afe-b695ec642d22" />


<img width="519" height="471" alt="Screenshot 2025-09-12 125948" src="https://github.com/user-attachments/assets/e5274586-613a-4555-8cf5-58137bc45887" />

- Next you're going to click on Computers Configuration.
- Hit the Policies folder drop down.
- Drop down the Windows settings folder.
- Drop down the Security Settings.
- Drop down the Account Policies > Left click Account Lockout Policy.
- Configure the settings in the right pane to these settings shown in the screenshots.

<img width="783" height="565" alt="Screenshot 2025-09-12 130120" src="https://github.com/user-attachments/assets/358ed4fd-8416-4004-9085-849d8ba11317" />


<img width="1154" height="313" alt="Screenshot 2025-09-12 130311" src="https://github.com/user-attachments/assets/1aa3922e-8ed8-4965-a6e5-edb524eac1ab" />











<p>


## Step 4: Enfore the Group Policy update

**We have to access our Client-1 machine to enforce the group policy update via the command line.**

- Login to your Client-1 machine as Jane Admin.


<img width="980" height="666" alt="Screenshot 2025-09-12 131951" src="https://github.com/user-attachments/assets/2e144ac0-5703-4509-a6ea-73b1383bd8bc" />



- In the Search bar, look up Command Prompt.
- Right click to run as administrator.
- You're going to type gpupdate /force

<img width="974" height="504" alt="Screenshot 2025-09-12 132302" src="https://github.com/user-attachments/assets/914d0608-8336-4853-8a42-c51f75becc6b" />

- This will update the Group Policy.

<img width="976" height="507" alt="Screenshot 2025-09-12 132339" src="https://github.com/user-attachments/assets/42d2b9ae-94f4-438d-9903-125e2539f93a" />









<p>


## Step 5: Attempt to login into Client-1 as a random user to lockout the account with the wrong password

**We're going to lockout an account on purpose.**

- Pick a radom user from your Active Directory (DC-1).
- Type in their password wrong several times.
- This should lockout their account.

<img width="967" height="631" alt="image" src="https://github.com/user-attachments/assets/32748153-18b1-48ed-880d-feea4af08069" />

- This error message appears:

<img width="554" height="144" alt="Screenshot 2025-09-12 133701" src="https://github.com/user-attachments/assets/ae7eacb0-3b33-4945-bc3b-e10c8ee50a10" />







<p>



## Step 6: Login to your osTicket virtual machine

**We're going to simulate the user submitting the ticket to the helpdesk to get their account unlocked.**

- Login to your osTicket VM with your credentials

<img width="993" height="506" alt="image" src="https://github.com/user-attachments/assets/d94bd80c-d3c7-43e1-83e9-0ef20ad96ae5" />



- Submit this ticket as the end user.
- We will go in as an agent to assign to ourselves and resolve this ticket.


<img width="842" height="988" alt="image" src="https://github.com/user-attachments/assets/0d486deb-35cc-45cc-a750-c2be7ed93f30" />

- Our helpdesk technician, John Doe, will login and overview the ticket.

<img width="466" height="598" alt="image" src="https://github.com/user-attachments/assets/5c2554e6-7b3a-460c-9606-7c70af1b6720" />

- John Doe will then send a reply to the user to let them know we're going to take care of them.


<img width="947" height="878" alt="Screenshot 2025-09-12 135530" src="https://github.com/user-attachments/assets/c69e0eea-3127-44f7-b2bd-5d32a4607f2c" />







<p>


## Step 7: Find the account in our Active Directory

**We're going back to our Domain Controller to find the end user's account in our Active Directory.**

- Go to Active Directory Users and Computers on the domain controller.
- Right click mydomain.com > find.
- Type in the end user's name

<img width="479" height="398" alt="Screenshot 2025-09-12 140006" src="https://github.com/user-attachments/assets/936472ce-8071-4a46-8db8-7530df106d47" />



<img width="513" height="510" alt="Screenshot 2025-09-12 140034" src="https://github.com/user-attachments/assets/a4caa2ac-5e55-4447-b0eb-4b1da9bb4eee" />

- Double click their name that's at the bottom.
- Go to the account tab.
- Hit the unlock account checkbox.
- Click Apply > OK


<img width="408" height="534" alt="Screenshot 2025-09-12 140110" src="https://github.com/user-attachments/assets/0e562cf9-7c8f-46d1-be45-ab6b062c81dd" />

- Go back to their name and right click > reset password.
- Type in their new temporary password.

<img width="376" height="253" alt="Screenshot 2025-09-12 140206" src="https://github.com/user-attachments/assets/416428ac-b6bd-46f2-b997-70d9d12d3cf1" />


<img width="325" height="146" alt="Screenshot 2025-09-12 140219" src="https://github.com/user-attachments/assets/b33fab52-4cd4-4d97-95c6-80a59a68e721" />







<p>





## Step 8: Resolve the Ticket

**We're going to reply to the end user that their account has been fixed and resolve the ticket.**

- Go back and reply to the end user that you have unlock their account and resetted their password.
- Press the "resolved" in the dropdown of Ticket status:
- Hit Post reply

<img width="950" height="999" alt="Screenshot 2025-09-12 141537" src="https://github.com/user-attachments/assets/608d9067-95a9-47b1-8986-c46c0cab8163" />






<p>

## Step 9: Attempt to login to Client-1 as the end user with the right password

**We're going to login to Client-1 as the end user with the right password this time.**

- Login to Client-1 as the end user
- They should now be able to login to their machine

  
<img width="973" height="574" alt="Screenshot 2025-09-12 142126" src="https://github.com/user-attachments/assets/1550a5af-66de-4720-b688-ee20c22ff849" />

- If you access Powershell, you can see that, we're logged into our Client-1 machine as beb.vov!

<img width="935" height="541" alt="image" src="https://github.com/user-attachments/assets/24237459-0921-4aec-b3bf-3f05ad15ec8d" />



## I hope this tutorial could represent Helpdesk flows and my experience with working with different tools used as a helpdesk professional!

<p>






