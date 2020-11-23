# Check compatibility
 
## System Requirements
•	Windows 10 64-bit: Pro, Enterprise, or Education (Build 16299 or later).For Windows 10 Home, see [Install Docker Desktop on Windows Home](https://docs.docker.com/docker-for-windows/install-windows-home/)


•	Hyper-V and Containers Windows features must be enabled.


•	The following hardware prerequisites are required to successfully run Client Hyper-V on Windows 10:
> * 64 bit processor with [Second Level Address Translation (SLAT)](https://en.wikipedia.org/wiki/Second_Level_Address_Translation)
> * 4GB system RAM
> * BIOS-level hardware virtualization support must be enabled in the BIOS settings. For more information, see [Virtualization](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization-must-be-enabled).
 
## Resource
•	[Windows releases](https://docs.microsoft.com/en-us/windows/release-information/)

> * From 2017-10-17 on
> * [KB 4043961](https://support.microsoft.com/help/4043961)
> * Version 1709 and on

•	Features enabled

> * [Hyper-V](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
> * [Container compatibility](https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility)
> * [Version troubleshooting ](https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility) 

•	SLAT [check](https://social.technet.microsoft.com/wiki/contents/articles/1401.hyper-v-list-of-slat-capable-cpus-for-hosts.aspx)
> * Powershell command systeminfo
> * At the bottom all yes or already running

•	Try without going into BIOS
> * If not working

•	BIOS settings are unique to each OEM

•	Google your manufacturer

•	Look for the advanced section
> * CPU
> * Enable setting with vm/virtual machine
> * May have an IOMMU setting

•	[AMD calls this AMD-V](https://docs.fedoraproject.org/en-US/Fedora/13/html/Virtualization_Guide/sect-Virtualization-Troubleshooting-Enabling_Intel_VT_and_AMD_V_virtualization_hardware_extensions_in_BIOS.html)

•	[Intel calls this VTd](https://docs.fedoraproject.org/en-US/Fedora/13/html/Virtualization_Guide/sect-Virtualization-Troubleshooting-Enabling_Intel_VT_and_AMD_V_virtualization_hardware_extensions_in_BIOS.html)

***
# Get Docker for Windows
[https://docs.docker.com/docker-for-windows/install/](https://docs.docker.com/docker-for-windows/install/)
>make sure to select the option to install needed WSL2 files
>‘Docker Desktop for Windows’ includes **_docker-compose_** 
# After install log out and back in
>I did not have to do any of the additional features on my laptop install (2020_nov_17) (ver 20H2 build 19042.630 with feature pack 120.2212.310)

### ** Previously I had to do all the following steps to get docker to function properly. **

# May need to enable/get WSL 2 (Windows Subsystem for Linux)
>[https://docs.docker.com/docker-for-windows/wsl/](https://docs.docker.com/docker-for-windows/wsl/)
>	* enable in windows - https://docs.microsoft.com/en-us/windows/wsl/install-win10
>	* I used the Ubuntu app from the Microsoft “store”
