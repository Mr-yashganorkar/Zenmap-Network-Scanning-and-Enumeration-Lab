## Introduction

Zenmap is the graphical user interface (GUI) for Nmap, a network scanning and security auditing tool. It provides an easy-to-use interface for performing network discovery, port scanning, service and version detection, and OS detection. In this project, Zenmap is used to scan the Metasploitable 2 target in an authorized lab environment and analyze the scan results.

## Objectives
- To understand the basics of Zenmap and GUI-based network scanning.
- To discover active hosts on a network.
- To identify open ports on the target system.
- To detect running services and their versions.
- To identify the operating system of the target machine.
- To analyze and understand Zenmap scan results.
- To gain practical experience with network scanning in an authorized lab environment.
  
  ## Requirements

- Kali Linux – Used as the main operating system.
- Zenmap – Used for GUI-based network scanning.
- Metasploitable 2 – Used as the target machine.
- VMware – Used to create the virtual lab environment.
- Network Connection – Required for communication between the virtual machines.
- Basic Networking Knowledge – Required to understand IP addresses, ports, and services.
  
## Step 1: Launch Zenmap and Identify Target
In this step, Zenmap is opened and the IP address of the Metasploitable 2 target machine is entered for scanning.

## Target IP
192.168.124.133

## Steps

1. Open Zenmap from the Applications menu.
2. Enter 192.168.124.133 in the Target field.
3. Select Ping scan from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete and check the result.
   
## Purpose

To verify that the Metasploitable 2 target machine is active and reachable on the network.

## Expected Result

Zenmap should display that the target host 192.168.124.133 is up.

## Result

The Metasploitable 2 target was successfully identified and found to be reachable on the network.

<img width="967" height="331" alt="image" src="https://github.com/user-attachments/assets/68036a3c-d10a-4c81-a7f5-76f258dd5855" />



## Step 2: Quick Scan

In this step, Zenmap is used to perform a quick scan of the Metasploitable 2 target to identify commonly used open ports and services.

## Target IP
192.168.124.133

## Profile
Quick Scan

## Steps
1. Open Zenmap.
2. Enter 192.168.124.133 in the Target field.
3. Select Quick Scan from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Check the Nmap Output and Ports/Hosts tabs for the results.
   
## Purpose

To quickly identify open ports and available services on the target machine.

## Result

The scan displays the open ports and services detected on the Metasploitable 2 target.

## Target

Metasploitable 2 – Authorized Lab Target

<img width="1716" height="862" alt="Screenshot 2026-11-28 192809" src="https://github.com/user-attachments/assets/08047218-c7ff-40b0-828b-ef7df7f73fe6" />


<img width="1716" height="867" alt="image" src="https://github.com/user-attachments/assets/49ad1dd5-edbb-4797-8d4e-7a0f8cb1cb09" />



## Step 3: Intense Scan

In this step, Zenmap is used to perform an intense scan to collect detailed information about the Metasploitable 2 target.

## Target IP
192.168.124.133

## Profile
Intense Scan

## Steps

1. Open Zenmap.
2. Enter 192.168.124.133 in the Target field.
3. Select Intense Scan from the Profile dropdown.
4. Click the Scan button.
5. Wait for the scan to complete.
6. Review the Nmap Output and Ports/Hosts tabs.
   
## Purpose

To collect detailed information about open ports, running services, service versions, and the operating system.

## Result
The Intense Scan provides detailed information about the Metasploitable 2 target and its running network services.

## Target
Metasploitable 2 – Authorized Lab Target


<img width="1721" height="917" alt="image" src="https://github.com/user-attachments/assets/eed38ca6-2ef0-4ef7-8a8f-7e2f5f4436fd" />


<img width="1715" height="892" alt="image" src="https://github.com/user-attachments/assets/ad5264b3-7d6d-4be2-92fe-1b3513c1ab3b" />



<img width="1711" height="900" alt="image" src="https://github.com/user-attachments/assets/bd8cf0eb-5084-4bdc-86a2-6f17ddeef5e1" />


<img width="1717" height="832" alt="image" src="https://github.com/user-attachments/assets/f47c9bf4-480f-476a-8996-d68abda69844" />



<img width="1707" height="710" alt="image" src="https://github.com/user-attachments/assets/f774ed56-57f7-4f94-9cb1-c6cbd4abb83c" />



<img width="1702" height="697" alt="image" src="https://github.com/user-attachments/assets/55bc4443-d243-42bd-8d1a-9bcdb0a97dfb" />


<img width="1707" height="702" alt="image" src="https://github.com/user-attachments/assets/3ee1d65f-3c88-4527-8a16-e654716ef534" />



<img width="1713" height="840" alt="image" src="https://github.com/user-attachments/assets/0c1842cf-a7f7-4483-80c0-f96ae309a709" />




## Step 4: OS Detection

In this step, Zenmap is used to identify the operating system of the Metasploitable 2 target machine.

## Target IP
192.168.124.133

## Profile
OS Detection

## Command

nmap -O 192.168.124.133

## Steps

1. Open Zenmap.
2. Enter 192.168.124.133 in the **Target** field.
3. Select the OS detection profile or use the command nmap -O 192.168.124.133.
4. Click the **Scan** button.
5. Check the **Nmap Output** tab for OS information.
   
## Purpose

To identify the operating system running on the target machine.

## Result

Zenmap attempts to identify the operating system and provides the detected OS information.

## Target

Metasploitable 2 – Authorized Lab Target



<img width="1696" height="837" alt="image" src="https://github.com/user-attachments/assets/9b122d9d-7e5e-4613-840d-cd4f7e5f1a9e" />



## Step 5: Regular Scan

In this step, Zenmap is used to perform a regular Nmap scan on the Metasploitable 2 target.

## Target IP

192.168.124.133

## Profile

Regular Scan

## Steps

1. Open Zenmap.
2. Enter 192.168.124.133 in the **Target** field.
3. Select **Regular Scan** from the **Profile**  dropdown.
4. Click the **Scan**  button.
5. Wait for the scan to complete.
6. Check the **Nmap Output** and **Ports/Hosts** tabs.
   
## Purpose

To identify open ports and the services available on the target machine using the default Nmap scanning method.

## Result

The Regular Scan displays the open ports and available services detected on the Metasploitable 2 target.

## Target

Metasploitable 2 – Authorized Lab Target


<img width="1916" height="802" alt="image" src="https://github.com/user-attachments/assets/0b92b1c4-9c39-4e60-9b9d-dc773ed5785a" />




<img width="1911" height="841" alt="image" src="https://github.com/user-attachments/assets/3153b288-2b22-4aba-a670-230453ebfddf" />




## Step 6: Quick Scan Plus

In this step, Zenmap is used to perform a Quick Scan Plus on the Metasploitable 2 target to quickly identify commonly used open ports and services.

## Target IP

192.168.124.133

## Profile

Quick Scan Plus

## Steps

1. Open Zenmap.
2. Enter 192.168.124.133  in the **Target**  field.
3. Select **Quick Scan Plus** from the **Profile**  dropdown.
4. Click the  **Scan**  button.
5. Wait for the scan to complete.
6. Check the **Nmap Output** and **Ports/Hosts** tabs.
   
## Purpose

To quickly identify open ports and available services on the target machine.

## Result

Zenmap displays the detected open ports and services on the Metasploitable 2 target.

## Target

Metasploitable 2 – Authorized Lab Target




<img width="1917" height="842" alt="image" src="https://github.com/user-attachments/assets/63e90dd8-6cff-401c-88ee-34d63007b690" />







<img width="1917" height="806" alt="image" src="https://github.com/user-attachments/assets/72b7b9b8-3ff2-4930-b93a-572f4b537eff" />









## Step 7: Scan Results Analysis

In this step, the results obtained from different Zenmap scans are reviewed and analyzed to understand the target system.

## Target IP

192.168.124.133

## Analysis

- The target host was successfully detected and found to be active.
- Multiple open ports were identified.
- Running network services were detected.
- Service and version information was obtained.
- The operating system was identified as a Linux-based system.
- Different Zenmap scan profiles provided different levels of network information.

  
## Purpose

To analyze the scan results and understand the open ports, services, and operating system information of the Metasploitable 2 target.

## Result

The Zenmap scans successfully provided useful information about the Metasploitable 2 target and its network services.



## Result Summary


Using Zenmap GUI, the target was successfully scanned. The scan displayed the open ports, running services, and service details of the target system. The results were analyzed through the Zenmap graphical interface.

## Conclusion


Using Zenmap GUI, the target system was successfully scanned. The scan helped identify open ports and running services, providing basic information about the target's network security.

## Regards


Yash Ganorkar Cyber Security Student
