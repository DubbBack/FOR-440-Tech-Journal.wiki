# Part #1 - Installing Zeek  
### In this part of the lab we will be installing Zeek on our ubuntu Linux systems. The easiest to copy and paste instructions would be to use your Kali system and SSH into your Ubuntu system.  
Kali Login:  
Username and password are kali  
### This can be done as:  
ssh username@10.2.10.210  

NOTE: The rest of the instructions below assumes you will be using your Kali system to run commands on your Ubuntu system through SSH.
Now, on your Ubuntu system, run the commands below (the commands can also be found [here](https://docs.zeek.org/en/current/install.html)).
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list  
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee  /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null  
sudo apt update  
sudo apt install zeek-6.0  
```
Now on your Ubuntu system, create a traffic directory and then copy the given Zeek script file to it from your Kali system. The steps to do that can be seen below:

Using your Ubuntu system: Create a directory for our testing
```
mkdir ~/traffic
```
Using your Kali system: Copying the file from kali to Linux (spaces added to make cmd clear):
```
scp     extract-all-files.zeek     champuser@10.2.10.210:~/traffic
```
One final thing before moving to work with Zeek! On your Linux system, edit your .bashrc file:
```
nano ~/.bashrc			OR			vim ~/.bashrc
```
Now navigate to the end of the file and add the following:
```
PATH=$PATH:/opt/zeek/bin
export PATH
```
Then exit your favorite editor and:
```
source ~/.bashrc
```
## Deliverable #1.1 – Show the version number of Zeek after installing it on your Linux system
<img width="336" height="92" alt="image" src="https://github.com/user-attachments/assets/096ebb07-49ea-4f2a-9a5c-579dae041f70" />  

# Part #2 – Capturing and Analyzing Network Traffic  
### Let us start our journey with Zeek by first capturing network traffic. This can be done using the following command. You can determine the interface using ifconfig command:  
```
sudo /opt/zeek/bin/zeek -i <interface> –C -w goad.pcap
```
Now go ahead and generate some traffic; this could be:  
ping to google.com and champlain.edu  
curl or wget to curl -o wikipedia.html https://wikipedia.org  
Downloading the SysInternal suite  

After completing the steps above, make sure to stop your Zeek traffic capture by pressing “Ctrl+c” on your keyboard.  

## Deliverable #2.1 – Run the Linux ‘file’ command against the goad.pcap file and provide a screenshot of the result.  
<img width="875" height="91" alt="image" src="https://github.com/user-attachments/assets/dfcc2390-7f82-4c61-a642-ccc457f7bfa3" />  

Now let's move on to analyzing the traffic within the Pcap file that we captured using Zeek and then checking what results we get.  

Use the command below to analyze the Pcap file using Zeek, and then answer the questions below:  
```
/opt/zeek/bin/zeek –Cr goad.pcap
```
## Deliverable #2.2 – How many files were created, and what do they represent?

## Deliverable #2.3 – Check the contents of the “conn.log” file. What does the headers in the file mean, and what do values such as (ts, uid, id.orig_h, id.orig_p, etc) represent?

Results generated with Zeek could be parsed using the “zeek-cut” command.  

Use the command below to test that:  
```
cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto
```
## Deliverable #2.4 – What are the results displayed, and how could we add to those results the duration and a unique identifier for each entry?

## Deliverable #2.5 – Where did you find the details for the domains you accessed in your testing? Provide answers for each of the three tests you made at the beginning of this part of the lab.

# Part #3 – Configuring Zeek using ZeekControl
### The Zeek could be controlled and configured using the ZeekControl shell. This shell provides the ability to check Zeek and to deploy, start, restart, and stop Zeek, plus other stuff.  

Use the command below to start the ZeekControl (requires administrative privileges and that’s the reason of using sudo):  
```
sudo /opt/zeek/bin/zeekctl
```
I assume you are provided with a shell and a [ZeekControl] command prompt. Check the status of the current deployment.  

## Deliverable #3.1 – What are the results for the following:  
- Status of Zeek  
- Type of deployment  
- Where is it running  
- When did it start  


You can use the help command to get an idea of what commands could be used, and for what they are used.  

## Deliverable #3.2 – Answer based on that the following:
- Print the disk usage stats  
- What scripts are currently loaded  
- What does the deploy command do  
- Where is the zeekbase and zeekscriptdir for Zeek  
- What is the running version of Zeek  
- Where are the logs of Zeek stored  


Make sure you have a deployed Zeek instance before you move on to the next part of the lab. Once that is done, exit the ZeekControl shell and move on to the next part of the lab.  


# Part #4 – Using Zeek Scripts
### With the help of written scripts, Zeek could provide more features to help you with your analysis. Let us turn into using a script to extract all files that were seen within the Pcap. Zeek scripts have the “.bro” (previously) or “.zeek” file extension.  

Download the PCAP files found [here](https://malware-traffic-analysis.net/2018/05/24/index2.html) or found [here](https://drive.google.com/drive/folders/1xrK8rzY8QY8j6w3hIBPDEAcH0nqSCPmH?usp=sharing) and then use the command below to run Zeek against each Pcap file, but this time applying the script to the work of Zeek which will extract all the files seen.  

Important Note: It is recommended to create a directory for each pcap file before proceeding, otherwise Zeek will overwrite the files.

Within pcap1 directory run:
```
sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap extract-all-files.zeek
```
Within pcap2 directory run:
```
sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-on-single-host.pcap
```
Provide answers to the deliverables below using the AD environment pcap file
## Deliverable #4.1 – After running the previous command, what changed in the directory where the results are stored?


## Deliverable #4.2 – How can we check what file types are extracted?


## Deliverable #4.3 – How can we identify each file and from where it was downloaded? (hint → think ☺ )

# Part #5 – Traffic Analysis using Zeek +Friends!
### In this part of the lab, we will start doing some recon against our domain environment and see how we can discover this using Zeek and our other friends we installed in the previous lab. 

### Task #1 - Clear Windows Event Logs  
Before we start our discovery process, it is always better to clear the logs on the target system so it can help you focus on one threat at a time. In order to clear the Windows Event Logs, use the command below with administrator privileges (use cmd.exe). It is better to do this on all systems, but if you are focusing on one system only, then make sure that you do this step on that system. For example, run the command below on the GOAD-DC01 system.
```
for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"
```

### Task #2 - Using CrackMapExec
Now, let’s start our discovery by running CrackMapExec using the smb protocol as seen below but make sure that your Zeek instance is running.  
```
sudo crackmapexec smb 192.168.56.1/24
```
Note: This is required to generate traffic so we learn how to analyze the traffic using Zeek and Windows Events later.

You are required to provide well explained answers with screenshots to the deliverables below as proof of completion.

## Deliverable #5.1 – Explain with screenshots as proof, which Zeek generated files will you use to analyze the traffic generated by Task #2. How will you do that? You need to show proof of the activity that CrackMapExec has generated.  

Now back to our Endpoint and using the Windows Event Logs.  

## Deliverable #5.2 – Check the Windows Event Logs for all of the events below and provide screenshots and explanations to your findings.  
- Network Connections  
- Null Sessions  
- User Enumeration  
- Weird User Logon/Logoff  
- Other findings?  

### Task #3 - Starting Fresh
Before moving forward in the lab, do the following:  
- Delete all Zeek Logs  
- Clear all Windows Event Logs  

### Task #4 - Running Nmap
In this task, let’s run a full nmap scan and save our results for later use against our domain. You are required to adjust the command below to include your Windows 11 system too! That has been left out for you to figure out yourself 😉
```
sudo nmap -Pn -p- -sC -sV -oA full_scan_goad 192.168.56.10-12,22-23
```
## Deliverable #5.3 – Explain with screenshots as proof, which Zeek generated files will you use to analyze the traffic generated by Task #4. How will you do that? You need to show proof of the activity that nmap has generated.

## Deliverable #5.4 – Check the Windows Event Logs for all of the events below and provide screenshots and explanations to your findings.
- Network Connections
- Null Sessions
- User Enumeration
- Weird User Logon/Logoff
- Other findings?

Important reminder that this will depend on the understanding of what each of those tasks do on the network level. If you have no idea what they do, I would recommend using Wireshark which you should be familiar with and running the task, then from there analyze the same task activity using Zeek. You will also need to use the Linux pipe and different Linux commands such as but not limited to sort, uniq, awk, etc.  

### Part #6 – Reflection
Please reflect on what you have learned from this lab.  

### Part #7 – Traffic Analysis using Zui (Optional)  
In this part of the lab, you are required to download Zui from [here](https://www.brimdata.io/download/) and then load the [malicious Pcap](https://malware-traffic-analysis.net/2018/05/24/index2.html) files we used in Part #4 of this lab. Then load each Pcap file into Zui and then answer the deliverables below.  

## Deliverable #7.1 – Show all of the executables that were downloaded and are seen within the “2018-05-24-Trickbot-infection-in-AD-environment.pcap” file.

## Deliverable #7.2 – Find a way to apply filters based on smb and find which null session connection was attempted to a domain not an IP address.

## Deliverable #7.3 – Find a way to apply filters based on http and find all the files that were downloaded and had the user-agent “WinHTTP loader/1.0”.  