# Server Setup
## Virtualization
I chose to use [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads) to create a separate learning environment where I can experiment with server configurations without modifying my host operating system.

I downloaded the [Windows Server 2025 ISO file](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025) from the Microsoft Evaluation Center. An ISO file is a digital dic image that contains the opearting system installation files.

## Virtual Machine Configuration

| Configuration | Value |
| --- | --- |
| Host OS | Windows 11 Home |
| Virtualization software | Oracle VirtualBox |
| RAM | 4 GB |
| CPU | 2 vCPUs |
| Storage | 60 GB (dynamically allocated) |

These resources need to be specified because a virtual machine operates as a separate computer while using the physical resources of its host.

## Operating System Installation 
I installed Windows Server 2025 Standard Evaluation (Desktop Experience).

I chose Desktop Experience because its graphical user interface (GUI) allows me to become familiar with server administration tools and configurations while developing my troubleshooting skills.

## Initial Server Configuration
After installation, I used Server Manager to configure the server. Server Manager is an administrative tool for managing local and remote servers, including server roles and features.

The following initial configurations were completed:
- Renamed the server to DC01 (Domain Controller 01) to reflect its intended role.
- Changed the time zone to Helsinki
- Configured the network settings for the lab environment
  - Further network configuration details are documented in [Network Configuration](network-configuration.md).


