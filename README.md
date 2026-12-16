<p align="center">
<img width="500" height="300" alt="Pronton VPN" src="https://github.com/user-attachments/assets/f3e93b94-a29a-4eb7-8418-a6c45fb7f638" />
</p>

<div align="center">
<h1>Proton VPN Setup and Configuration</h1>
</div>

<p>This tutorial demonstrates how to deploy an Azure virtual machine, configure Proton VPN, and observe its impact on public IP addresses and geographic location.</p>

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop (RDP)
- Proton VPN
- WhatIsMyIPAddress.com

<h2>Operating Systems Used </h2>

- Windows 10 Pro (Version 22H2, x64)

<h2>List of Prerequisites</h2>

- Microsoft Azure subscription
- Azure Virtual Machine Windows 10, 4 vCPUs
- Proton VPN account
- Remote Desktop client 

<h2>High-Level Deployment and Configuration Steps</h2>

- Step 1: Create and Configure the Azure Virtual Machine
- Step 2: Connect to the Virtual Machine Using Remote Desktop
- Step 3: Identify the Original Public IP Address
- Step 4: Download and Install Proton VPN
- Step 5: Connect to a Proton VPN Server
- Step 6: Verify the Public IP Address and Geographic Location
- Step 7: Compare Location-Based Website Results

<h2>Implementation Steps</h2>

<br />

<p>
Start by creating a virtual machine in Microsoft Azure.
</p>

<!--Replace Pic 1-->
<img src="https://github.com/user-attachments/assets/e7bbd916-aaab-4319-ba99-b71104f8a810" />

<br />
<br />

Rename the resource group to **vpn-test**, rename the virtual machine to **VPN-Test**, and set the region to **East US**.

<!--Replace Pic 2-->
<img src="https://github.com/user-attachments/assets/3c876dc4-d1eb-456c-9da9-95b66efd5457" />

<br />
<br />

Select an appropriate region for the VM size and choose **Windows 10 Pro, version 22H2, x64 Gen2** as the image. Create the login credentials, confirm the licensing terms, and click **Next** until you reach the **Review + Create** page.

<!--Replace Pic 3-->
<img src="https://github.com/user-attachments/assets/3994e8d5-7d06-4095-9460-0395db02f198" />

<br />

<!--Replace Pic 4-->
<img src="https://github.com/user-attachments/assets/91d4df7a-1b25-4318-9849-8ad303ae408c" />

<br />
<br />

Review the configuration to ensure all settings are correct, then **click** Create to deploy the VM.

<!--Replace Pic 5-->
<img src="https://github.com/user-attachments/assets/167bc071-6263-410e-a0fb-d777c340b942" />

<br />
<br />

After deployment is complete, navigate back to **Virtual Machines**. Copy the VM's public IP address, paste it into **Microsoft Remote Desktop**, and log in using the credentials you created.

<!--Replace Pic 6-->
<img src="https://github.com/user-attachments/assets/609f7765-eaf4-41ef-9fdf-a99cae0496c8" />

<br />

<!--Replace Pic 7-->
<img src="https://github.com/user-attachments/assets/7ae548ea-b003-4543-bcd2-e3826799d48f" />

<br />
<br />

<p>
From my personal computer, I first check my public IP address using WhatIsMyIPAddress.com. Then, I check the public IP address from within the virtual machine using the same website, with Proton VPN installed and running.
</p>

<!--Replace Pic 8-->
<img src="https://github.com/user-attachments/assets/5684b67a-ae9f-4f48-bb3e-50625af49fed" />

<br />
<br />

<p>
I repeat the same process within the virtual machine, this time with Proton VPN disconnected, and take note of its public IP address.
</p>

<!--Replace Pic 9-->
<img src="https://github.com/user-attachments/assets/254b1f60-524b-4e47-ac00-c781048b28d1" />

<br />
<br />

Sign up for a Proton VPN account, log in, and download the appropriate version of the application to the VM (i.e., **Windows 10/11 (x64)**).

<!--Replace Pic 10-->
<img src="https://github.com/user-attachments/assets/6446acb6-f584-414b-8a2d-2d98cb99facc" />

<br />

<!--Replace Pic 11-->
<img src="https://github.com/user-attachments/assets/1c30ec9e-3ed7-4274-9552-db083fea10ab" />

<br />
<br />

Open the downloaded file, click **OK**, then click **Next** to proceed with the setup. Finally, click **Install** to install the application.

<!--Replace Pic 12-->
<img src="https://github.com/user-attachments/assets/d3660ab9-ab81-4320-a101-ba33e1764266" />

<br />
<br />

<p>
Log in to Proton VPN and establish a connection. If applicable, select a server in a different country for this project.
</p>

<!--Replace Pic 13-->
<img src="https://github.com/user-attachments/assets/6c2b90ed-05a8-4d32-a263-00893f9e1610" />

<br />

<!--Replace Pic 14-->
<img src="https://github.com/user-attachments/assets/61dd805e-230e-4e3d-9f4b-9c496c893f93" />

<br />
<br />

<p>
Refresh the WhatIsMyIPAddress website opened earlier and observe the displayed IP address. Note the IP address and the country associated with the currently connected VPN server.
</p>

<!--Replace Pic 15-->
<img src="https://github.com/user-attachments/assets/e95bc1dd-ea24-4ec3-8d32-731cac76f5a8" />

<br />
<br />

<p>
To conclude the lab, visit a mainstream website from both your personal computer and the virtual machine with Proton VPN enabled. Observe any differences in website content, regional settings, language, or location-based results.
</p>

<!--Replace Pic 16-->
<img src="https://github.com/user-attachments/assets/15bdb984-a795-462e-a7ad-f37f52752bcd" />

<!--Replace Pic 17-->
<img src="https://github.com/user-attachments/assets/f709bb60-6097-4652-9cd0-f66e83559e9b" />

<!--Replace Pic 18-->
<img src="https://github.com/user-attachments/assets/8edaaf3a-45da-4051-bd35-244c7d3261dc" />

<br />
<br />

This officially concludes the VPN tutorial.
