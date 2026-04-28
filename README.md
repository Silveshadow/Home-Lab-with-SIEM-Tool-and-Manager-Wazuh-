# Home Lab with SIEM Tool and Manager [Wazuh]
I created a SIEM manager and a SIEM agent account to experience a real work SOC environment.

## Project Overview 

In this first photo I created a virtualized lab environment using Oracle VirtualBox to simulate an enterprise security infrastructure. Within this environment, I deployed a Linux-based virtual machine using an Ubuntu ISO image, ensuring a stable and widely supported operating system for security operations.

![Step 1.png](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%201.png)


# Step 2:

 In the second photo I configured the virtual machine with appropriate system resources, including sufficient CPU allocation, memory, and storage. This step was critical to handle log ingestion, indexing, and real-time analysis workloads typically associated with SIEM platforms.


![Capture](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%202.png)

# Step 3

After establishing the system baseline, I installed and configured the Wazuh SIEM solution via the command-line interface. This included adding the official Wazuh repository, importing GPG keys for package verification, and executing the automated installation script. The deployment successfully initialized core components such as the Wazuh manager, indexer, and dashboard, enabling centralized log collection, threat detection, and security monitoring capabilities. I also created credentials to login to the dashboard.

![Capture3](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%203.png)

# Step 4

I accessed the Wazuh dashboard by navigating to the Linux host’s IP address over HTTPS (port 443), confirming secure connectivity to the SIEM interface.


![Capture2](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%204.png)

# Step 5

Upon successful authentication, I reviewed the centralized dashboard, which provided visibility into security events, alerts, and identified vulnerabilities across the environment. The interface allowed me to monitor alert severity levels and gain insight into potential threats and system exposures in real time.


![Capture2](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%205.png)

# Step 6

To extend endpoint visibility, I deployed the Wazuh Agent on a Windows system. After installation, I configured the agent to communicate with the Wazuh manager by specifying the manager’s IP address and importing the authentication key. This enabled secure registration of the endpoint.

![Capture2](https://github.com/Silveshadow/Home-Lab-with-SIEM-Tool-and-Manager-Wazuh-/blob/main/Step%206.png)

# Step 7

Now to make sure to enter no for NAT/Port Forwarding.

![Captureii](https://github.com/Silveshadow/Social-Engineering-using-SET/blob/main/Screenshot%202025-09-15%20113134.png)

# Step 8

Now to enter the Host IP address

![Capture;;](https://github.com/Silveshadow/Social-Engineering-using-SET/blob/main/Screenshot%202025-09-15%20113240.png)

# Step 9

Now proceeding with the steps selecting option 3: Facebook email template, option 46: Metasploit Browser Autopwn, option 2: Windows reverse TCP Meterpreter, enter port 443, and then wait for the system to finish processing.

![eee](https://github.com/Silveshadow/Social-Engineering-using-SET/blob/main/Screenshot%202025-09-15%20113258.png)

# Step 10


![Capturedd](https://github.com/Silveshadow/Social-Engineering-using-SET/blob/main/Screenshot%202025-09-15%20113317.png)

#Step 11

![Capturedd](https://github.com/Silveshadow/Social-Engineering-using-SET/blob/main/Screenshot%202025-09-15%20113352.png)

