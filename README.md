<p align="center">
<img width="500" height="300" alt="Pronton VPN" src="https://github.com/user-attachments/assets/f3e93b94-a29a-4eb7-8418-a6c45fb7f638" />
</p>

<div align="center">
<h1>Proton VPN Setup and Configuration</h1>
</div>

<p>
This tutorial demonstrates how to deploy an Azure virtual machine, configure Proton VPN, and observe its impact on public IP addresses, geographic location, and location-based website content.
</p>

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

<img width="2880" height="1525" alt="pic" src="https://github.com/user-attachments/assets/aff11a76-d358-4b0e-a9e7-514b74b97786" />

<br />
<br />

Rename the resource group to **vpn-test**, rename the virtual machine to **VPN-Test**, and set the region to **East US**.

<img width="1906" height="886" alt="pic2" src="https://github.com/user-attachments/assets/1aa49362-03c3-4292-a5ae-77c8553e59b0" />

<br />
<br />

Select an appropriate region for the VM size and choose **Windows 10 Pro, version 22H2, x64 Gen2** as the image. Create the login credentials, confirm the licensing terms, and click **Next** until you reach the **Review + Create** page.

<img width="1906" height="886" alt="pic3" src="https://github.com/user-attachments/assets/58e63677-c17b-4ae6-b36d-bfe4a63f0167" />

<br />

<img width="1906" height="1212" alt="pic4" src="https://github.com/user-attachments/assets/beb7ce77-18e5-42c0-9e77-42021681254f" />

<br />
<br />

Review the configuration to ensure all settings are correct, then **click** Create to deploy the VM.

<img width="2182" height="1462" alt="pic5" src="https://github.com/user-attachments/assets/8297aa68-4419-48c8-b366-15e5e67bd16d" />

<br />
<br />

After deployment is complete, navigate back to **Virtual Machines**. Copy the VM's public IP address, paste it into **Microsoft Remote Desktop**, and log in using the credentials you created.

<img width="2226" height="1200" alt="pic6" src="https://github.com/user-attachments/assets/31158405-985b-439c-bd17-8d463ebedeef" />

<br />

<img width="1302" height="1300" alt="pic7" src="https://github.com/user-attachments/assets/34893ebc-bbca-499c-9d40-2c72151ea62f" />

<br />
<br />

<p>
From my personal computer, I first check my public IP address using WhatIsMyIPAddress.com. Then, I check the public IP address from within the virtual machine using the same website, with Proton VPN installed and running.
</p>

<img width="1920" height="927" alt="pic8" src="https://github.com/user-attachments/assets/69e4a46d-3a84-47ab-afd2-10481d6dc905" />

<br />
<br />

<p>
I repeat the same process within the virtual machine, this time with Proton VPN disconnected, and take note of its public IP address.
</p>

<img width="1884" height="1486" alt="pic9" src="https://github.com/user-attachments/assets/f270453a-907d-454e-ae15-2b6681be36d8" />

<br />
<br />

Sign up for a Proton VPN account, log in, and download the appropriate version of the application to the VM (i.e., **Windows 10/11 (x64)**).

<img width="1884" height="1486" alt="pic10" src="https://github.com/user-attachments/assets/ff9ca220-bd08-426c-bc80-fb352d78860d" />

<br />

<img width="1506" height="1278" alt="pic11" src="https://github.com/user-attachments/assets/f14f9fcb-2b86-4dc3-8af1-3233cf587a8e" />

<br />
<br />

Open the downloaded file, click **OK**, then click **Next** to proceed with the setup. Finally, click **Install** to install the application.

<img width="1506" height="1278" alt="pic12" src="https://github.com/user-attachments/assets/8663bccc-1cd1-4075-986a-3d46b9e43a64" />

<br />
<br />

<p>
Log in to Proton VPN and establish a connection. If applicable, select a server in a different country for this project.
</p>

<img width="1999" height="1301" alt="pic13" src="https://github.com/user-attachments/assets/5a12f821-9cda-4ce2-9bc8-e9f3e5006709" />

<br />

<img width="1999" height="1301" alt="pic14" src="https://github.com/user-attachments/assets/4faa6f40-6f0b-470a-a0ea-9e0b4263f67d" />

<br />
<br />

<p>
Refresh the WhatIsMyIPAddress website opened earlier and observe the displayed IP address. Note the IP address and the country associated with the currently connected VPN server.
</p>

<img width="1777" height="1338" alt="pic15" src="https://github.com/user-attachments/assets/76344b34-1325-4e0c-960f-b76d524ff8ab" />

<br />
<br />

<p>
To conclude the lab, visit a mainstream website from both your personal computer and the virtual machine with Proton VPN enabled. Observe any differences in website content, regional settings, language, or location-based results.
</p>

<img width="1781" height="1338" alt="pic16" src="https://github.com/user-attachments/assets/bba55c5e-d9e5-42a5-a5a4-24b43d6919e2" />

<img width="1781" height="1198" alt="pic17" src="https://github.com/user-attachments/assets/6b975f39-199f-441a-9129-ba395e88fced" />

<br />
<br />

This officially concludes the VPN tutorial.
