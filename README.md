# Home SIEM with Wazuh - Project Write-up

## Overview
This project was created to setup a home Security Information and Event Management (SIEM) using Wazuh, an open-source security monitoring platform. Driven by curiosity, I wanted to understand how security event are generated, collected, and analysed through a SIEM. The main goal of this project was to gain practical experience using a SIEM, log anaylsis, and threat detection, where I can supervise my home network with these activities. 

## Objectives
1. SIEM Deployment - Set up Wazuh SIEM server on an Ubuntu Server (VM).
2. Endpoint Monitoring - Connect Windows and Kali Linux to Wazuh.
3. Log Collection - Understand how security events are collected and analysed.
4. Threat Detection - Test whether Wazuh can detect suspicious activities.
5. Troubleshooting - Gain practical experience in identifying and resolving configuration and connectivity issues involving a SIEM. 


## Architecture

1. Tools and Technologies
| Component               | Purpose                                 |
| ----------------------- | --------------------------------------- |
| VMwareWorkstation Pro   | Hosts the virtual machines              |
| Ubuntu server 24.04 LTS | Hosts the Wazuh SIEM                    |
| Wazuh                   | Collects and analyses security events   |
| Windows                 | Monitored endpoing using Wazuh agent    |
| Kali Linux              | Linux endpoint using Wazuh agent        |
| Windows Defender        | Provides antivirus detection events     |
| Sysmon                  | Provides detailed Windows activity logs |

2. Network Cofiguration
The Ubuntu Wazuh Server's network connection was set to bridged rather than VMware's virtual NAT, so that it can be treated as a separate device from my computer and communicate with other devices, which simulates the usual topology in setting up SIEM and devices to monitor.

With bridged networking configured with my Kali Linux VM as well, it now has the same network as my Ubuntu VM Wazuh server, and my laptop, therefore, they can communicate with each other. 

I also had to make sure that my Ubuntu's IP doesnt keep on changing because I don't want to configure my Wazuh Agent's ossec configuration file everytime I turn it off. So, I gave my Ubuntu Wazuh Server a static IP by configuring it using DHCP reservation in my Router's admin page.


3. Architecture Diagram
![siem-architecture](siem-architecture.jpg)

## Implementation
1. Ubuntu Server Setup
To setup the Ubuntu server, I had to download VMware Workstation Pro and the Ubuntu server 24.04 LTS version ISO file. Then I basically just installed Ubuntu into VMware, but I had to configure the VM's network to bridged.

2. Wazuh Installation
Once Ubuntu was setup, I installed Wazuh Server by following the instruction on their website. The command was `curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`

3. Agent Configuration
After that, since my Ubuntu Wazuh Server is on the same network as my laptop, I can access the Wazuh dashboard using my Server's IP. Once logged in, I navigated to Wazuh, and clicked add agent. I selected Windows, enter the Server's IP, and copy the generated PowerShell command. 

From there, I had to open PowerShell as administrator, paste and run the script, start the agent, and set it to automatically run as soon as Windows boot by running: 
`NET START WazuhSvc`
`Set-Service -Name WazuhSvc -StartupType Automatic`

Going back to Wazuh's dashboard, I can see one Agent connected. 

I wanted another agent so, I installed another VM machine into my VMware, this time, it a Kali Linux with the same network configuration. Then, I did the same thing as I did on my Windows machine, with my Kali Linux.


4. Security Monitoring Configuration
There were three security monitoring features I configured with my agent, which are: File Integrity Monitoring, Windows Defender event collection, and Sysmon Integration.

- **File Integrity Monitoring**
The configuration file for Wazuh Agent can be seen on the following:
- Windows: `C:\Program Files (x86)\ossec-agent\ossec.conf`
- Linux : `/var/ossec/etc/ossec.conf`

I edited the xml file and put `<directories> check_all="yes" realtime="yes">C:\FIM_TEST<directories>` under the File Integrity Monitoring section and syscheck for both configuration files. Then I had to restart the Wazuh Agent using:
- Windows: `Restart-Service -Name WazuhSVC`
- Linux: `sudo systemctl restart wazuh-agent`

- **Windows Defender Integration**
Almost at the end of the config file, I appended the following:
```xml
<localfile>
  <location>Microsoft-Windows-Windows Defender/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

- **Sysmon Integration**
Just under the Windows Defented Integration Section, I appended the following:
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
- **Custom Rule Detection**
I also added some custom rule detection by going to Wazuh dashboard rules page. Finding local_rules.xml, I added a group by appending:
```xml
<group name="sysmon, custom">
    <rule id="100002" level="8">
        <if_group>sysmon_event1</if_group>
        <description>Custom Alert: Sysmon Process Creation Detected</description>
        <group>sysmon_process_creation,</group>
    </rule>
</group>
```

5. Verification
After completing the installation and configuration, I verified that the Wazuh Manager and its agents were running correctly. On the Ubuntu Server, I used systemctl to check the status of the Wazuh Manager service.

I then accessed the Wazuh dashboard to check whether the Windows and Kali Linux agents were connected and displaying an active status. I also checked the agent services on both endpoints to ensure they were running.

Finally, I inspected the security events in the Wazuh dashboard to confirm that logs were being collected from the monitored endpoints.

![connected-agents.png](screenshots/connected-agents.png)

## Detection Testing
1. File Integrity Monitoring (FIM) Test
Since the agent is monitoring the `FIM_TEST` directory under the `C:` folder, I created a dictionary, with the same name, and created a text file called `test.txt`, then I modified the file, and then at last, deleted it.

Under the file integrity monitoring page of the Wazuh dashboard, the agent was successful in detecting and sending reports about addition, modification, and deletion to the server.

![fim-detection](fim-detection.png)

2. Virus Detection Testing
I downloaded the EICAR antivirus test file, which is desinged to safely test antivirus detection without using actual manware. After generating the test file on the Windows endpoint, I checked whether whether Windows Defender detected it and whether the event was reported to Wazuh

![eicar-detection](screenshots/eicar-detection.png>) 

3. Sysmon Process Monitoring Test
To test process monitoring, I executed a process on the Windows endpoint to generate a Sysmon process creation event. I then checked the Wazuh dashboard to verify whether the event was collected and reported by the agent.

![sysmon-detection](screenshots/sysmon-detection.png)

## Challenges
One of the main challenges I encountered during this project was the changing IP address of the Ubuntu Server. Whenever the server's IP address changed, the Wazuh agents could no longer communicate with the server using their existing configuration.

Another challenge was testing Windows Defender, as the EICAR test file was not immediately detected in some instances. This required further investigation and testing to understand how antivirus detection events were generated and reported to Wazuh.


## Results
The implementation of the home SIEM using Wazuh was successful. Both Windows and Kali Linux were configured as monitored endpoints.

Through detection testing, I verified that Wazuh could collect and display security events, including file creation, modification, deletion, and antivirus detections.

The project demonstrated how security events from different endpoints can be collected and analysed through a centralised monitoring platform.

## Lessons Learned
Through this project, I gained a better understanding of:
- How a SIEM works and how its components communicate.
- How security events are generated, collected, and analysed.
- How to install and configure Wazuh agents on different operating systems.
- How File Integrity Monitoring and antivirus event monitoring work.
- How to troubleshoot network connectivity and agent configuration issues.
- How to investigate security alerts using the Wazuh dashboard.

I also learned that the effectiveness of a SIEM depends on its configuration, the events being monitored, and the detection rules being used.

## Future Improvements
There are several improvements that could be made to this project in the future:
- Identify and monitor directories that contain important or sensitive files rather than monitoring unnecessary directories.
- Develop additional custom detection rules for suspicious activities.
- Integrate my Raspberry Pi running the Cowrie SSH honeypot with Wazuh.
- Configure automated notifications for high-severity security alerts.
- Conduct additional detection tests to better understand the capabilities and limitations of Wazuh.

## References
- [UsmanPrime — Wazuh Setup Guide](https://github.com/UsmanPrime/Wazuh-Setup)
- [Wazuh Official Documentation](https://documentation.wazuh.com/)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [EICAR Antivirus Test File](https://www.eicar.org/download-anti-malware-testfile/)