# Part 1: Verify Access to the GOAD Environment  

This section ensures that you can log into your GOAD environment and verify access to all the Virtual Machines (VMs) that are critical for the lab. You will confirm connectivity to the GOAD 5 VMs, the Windows 11 Client, Kali Linux (for threat simulation), and the Ubuntu VM (for monitoring tools). This step ensures you are set up to work seamlessly across all systems for the tasks ahead.

Log in to the GOAD Environment:  
Open your web browser and navigate to our lab environment.  
Use your Champlain College credentials to log in.  

Verify Access to the Virtual Machines (VMs):  
Ensure you have access to the following VMs:  
GOAD 5 VMs:  
These are pre-configured Windows servers that you’ll be using throughout the course.  
Note their IP addresses and their host names.
### Windows 11 Client:  
Verify you can log in using the credentials provided.  
Creds: champuser and Ch@mpl@1n!26  
### Kali Linux VM:  
Login and confirm you can access it.  
This will serve as your Threat Actor system.  
Creds: kali and kali  
### Ubuntu VM:  
Login via SSH or the terminal console.  
This VM will be used to install Zeek and Velociraptor.  
Creds: champuser and Ch@mpl@1n!26  

## Deliverable #1 - Show proof that you have successfully accomplished all of the tasks above.  
<img width="1563" height="835" alt="Screenshot 2026-08-26 092645" src="https://github.com/user-attachments/assets/f26ce1af-52c1-430c-94da-01a5c51b1a71" />  
<img width="1467" height="851" alt="Screenshot 2026-08-26 092743" src="https://github.com/user-attachments/assets/319346ee-9f20-4cb0-ab2d-fb9e78a3f97b" />  
<img width="1514" height="874" alt="Screenshot 2026-08-26 093735" src="https://github.com/user-attachments/assets/cb49901b-93a6-40a0-94ec-2d8b2bd16a39" />  

# Part 2: Install Sysmon and Configure Logging  
In this part, you will install Sysmon (System Monitor) on all Windows systems in your environment. Sysmon provides detailed logs of system activity, including process creation, network connections, and file changes. By setting up Sysmon, you’ll gain visibility into system behaviors, which is essential for identifying suspicious activities and conducting forensic analysis. You are required to use Sysmon Config Pusher to simplify the deployment of Sysmon configurations across multiple systems.  

### Download Sysmon:  
Visit the official Sysinternals page:  
[downloads/sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
 
Download the Sysmon executable and the Sysmon Configuration file:  
Use this recommended configuration: [Sysmon Config](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml).  
### Download Sysmon Config Pusher  
Sysmon Config Pusher can be downloaded from here: https://github.com/LaresLLC/SysmonConfigPusher/releases  
For our class we will be using the Sysmon configuration found here: [configuration](https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml)  

In general, Sysmon could be installed using the steps below, but the Sysmon Configuration Pusher makes it much easier to deploy Sysmon and different configurations! The steps below are just for your reference!  
### Install Sysmon:  
Copy the Sysmon executable and configuration file to each Windows VM.  
Open a Command Prompt or PowerShell as Administrator.  
Run the following command to install Sysmon with the configuration file:  
sysmon.exe -accepteula -i sysmonconfig-export.xml  

Verify the installation by running:  
sysmon.exe -c  

### Verify Log Collection:
Ensure that Sysmon is generating logs by checking the Windows Event Viewer:
Navigate to Applications and Services Logs > Microsoft > Windows > Sysmon/Operational.
Confirm that the logs are being collected and include process creation and network connections.  
This can be done by performing the following:  
Opening Notepad  
Ping goog.com  

## Deliverable #2 - Show proof that you have successfully installed Sysmon on all Windows Systems and that you have verified that the Sysmon logging is working correctly.

# Part 3: Installing and Configuring Velociraptor  
This section involves setting up Velociraptor on the Ubuntu VM as a server. Velociraptor is a powerful open-source digital forensics and incident response tool. By installing and configuring it, you’ll establish a central platform to monitor and collect forensic data from endpoints in your environment.  
### Download Velociraptor:  
Visit [Velociraptor’s official site](https://www.velocidex.com/)  
Download the latest Velociraptor binary for Linux.  
### Install Velociraptor Server:  
Move the downloaded binary to a directory of your choice (e.g., /opt/velociraptor).  
Run the following commands to set up Velociraptor as a server:  
chmod +x velociraptor-v0.77.2-linux-amd64  
sudo ./velociraptor-v0.77.2-linux-amd64 config generate -i  

Follow the interactive prompts to configure the server (e.g., specify port, certificate settings, etc.).

### Start Velociraptor Server:  
Run the following command to start the server:  
sed -e '/bind_address:/{s/127.0.0.1/10.3.10.210/}' -i server.config.yaml  
sudo ./velociraptor-v0.77.2-linux-amd64 frontend -config server.config.yaml  
### Verify Installation:  
Open a web browser and navigate to the Velociraptor web interface (URL will be shown during setup).  
Log in using the credentials generated during the setup.  

## Deliverable #3 - Provide proof of Velociraptor running on the Ubuntu server.  
<img width="1631" height="936" alt="image" src="https://github.com/user-attachments/assets/8ea04001-a159-42e9-b95c-d4197187d735" />
  
# Part 4: Deploy Velociraptor Agents  
In the final part, you will deploy Velociraptor agents to all Windows VMs in the GOAD environment. These agents will connect back to the Velociraptor server, enabling endpoint monitoring and response. This step ensures you can collect and analyze forensic data from each Windows machine, completing the monitoring and analysis setup.  
### Download the Velociraptor Agent:  
From the Velociraptor web interface, generate an agent for Windows by navigating to the Server Artifacts section and creating a New Collection.  
Specify the server address and download the pre-configured agent binary.  
Keep all settings defualt here   
<img width="1340" height="838" alt="image" src="https://github.com/user-attachments/assets/4dd2efad-525f-47a4-af66-04778bbad9a5" />  
If the review tab looks like this then click launch.  
Next click on the collection and select "Uploaded Files"
# currently stopped here  
### Install the Agent:  
Copy the agent to each Windows VM.  
Run the agent installer as Administrator using the following command:  
velociraptor.exe --config client.config.yaml  
### Verify Agent Connection:  
Check the Velociraptor web interface to confirm that all Windows VMs have connected and are reporting data.  
Test by running a basic query from the interface (e.g., list processes).  

## Deliverable #4 - Provide proof that the Velociraptor agent has been installed on all of the Windows systems.  
