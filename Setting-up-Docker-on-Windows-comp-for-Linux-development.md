# Check compatibility
 
## System Requirements
•	Windows 10 64-bit: Pro, Enterprise, or Education (Build 16299 or later).For Windows 10 Home, see [Install Docker Desktop on Windows Home](https://docs.docker.com/docker-for-windows/install-windows-home/)


•	Hyper-V and Containers Windows features must be enabled.


•	The following hardware prerequisites are required to successfully run Client Hyper-V on Windows 10:
> * 64 bit processor with [Second Level Address Translation (SLAT)](https://en.wikipedia.org/wiki/Second_Level_Address_Translation)
> * 4GB system RAM
> * BIOS-level hardware virtualization support must be enabled in the BIOS settings. For more information, see [Virtualization](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization-must-be-enabled).
 
## Resource
•	Windows releases

> * From 2017-10-17 on
> * KB 4043961
> * Version 1709 and on

•	Features enabled

> * Hyper-V
> * Container compatibility
	    Buddy may need same windows version
> * Version troubleshooting 

•	SLAT check
o	Powershell command systeminfo
o	At the bottom all yes or already running
•	Try with out going into BIOS
o	If not working
•	BIOS settings are unique to each OEM
•	Google your manufacturer
•	Look for the advanced section
o	CPU
o	Enable setting with vm/virtual machine
o	May have an IOMMU setting
•	AMD calls this AMD-V
•	Intel calls this VTd
