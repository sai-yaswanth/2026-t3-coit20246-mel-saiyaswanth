# Week 2 | Computer Systems and Applications

## TASK 1 Knowledge Test
![Knowledge Test](./Week%202/Images/week2-task1-knowledgetest.png)
## TASK 2 View Your Computer Information
In this task, I used Windows PowerShell to check the hardware and operating system information of my computer. I wanted to understand what processor my computer uses, how much RAM is available, how much disk space I have and which version of Windows is installed.

2. Commands Used

First, I opened Windows PowerShell and used the cd $home command to move to my home directory. After that, I ran different commands to collect the computer information.

The following commands were used:

To check the processor:

Get-CimInstance Win32_Processor | Select-Object Name

To check the RAM:

Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory

To check the disk size and free space:

Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | Select-Object DeviceID, Size, FreeSpace

To check the Windows version:

Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture

3. Computer Information

After running these commands, I collected the following information about my computer.

Component

Information

Processor (CPU)

[12th Gen intel(R) core(TM) i5-1240p]

Total RAM

[16849297408 bytes]

Disk Size

[492259241984 bytes]

Free Disk Space

[260733243392 bytes]

Operating System

[Microsoft Windows 11]

OS Architecture

[64-bit]

![Computer Info](./Week%202/Week%202/Images/week2-task2-computerinfo.png)

