# Week 2 | Computer Systems and Applications

## TASK 1 Knowledge Test
The following is the Screenshot of my Knowledge Test 2.
![Knowledge Test](./images/week2-task1-knowledgetest.png)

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

Component Information

Processor (CPU): [12th Gen intel(R) core(TM) i5-1240p]

Total RAM: [16849297408 bytes]

Disk Size: [492259241984 bytes]

Free Disk Space: [260733243392 bytes]

Operating System: [Microsoft Windows 11]

OS Architecture: [64-bit]

![Computer Info](./images/week2-task2-computerinfo.png)
Fig (T2) computer info

# TASK 3 Deploy Linux Web Server in VirtualBox

1. Boot Manager and Linux Kernel

After importing and starting the OpenWRT appliance in VirtualBox, I opened the Linux terminal to identify the boot manager and kernel information.

Boot Manager: GRUB

I identified GRUB as the boot manager by checking the /boot/grub directory. I used the command ls -la /boot/grub and found files such as boot.img, core.img and grub.cfg. I then used the command cat /boot/grub/grub.cfg to view the configuration file. It showed two boot options: OpenWrt and OpenWrt (failsafe). Based on these files and the configuration, I identified GRUB as the boot manager.

Boot manager name: GRUB

Boot manager version: Exact version not confirmed in the available system.

Linux Kernel

To find the Linux kernel version, I used the command uname -r in the terminal. The output displayed 5.10.161. I also checked the /boot directory and found a file named vmlinuz, which is the kernel image used by the system.

Kernel name: Linux

Kernel image: /boot/vmlinuz

Kernel version: 5.10.161


![Kernal](./images/week2-task3-bootfiles.png)

  Fig (T3a) Bootfiles

2. My Description of VirtualBox and OpenWRT

VirtualBox is a software that allows us to run another operating system inside our existing computer without changing the main operating system. It creates a virtual computer where we can install and test different operating systems. OpenWRT is a Linux-based operating system mainly designed for routers and networking devices. It helps users manage network connections, IP addresses, firewall settings and other network features. In this tutorial, I used VirtualBox to run OpenWRT as a virtual machine on my computer.


![bootfiles](./images/week2-task3-grub.png)

   Fig (T3b) Grub

![grub](./images/week2-task3-grub.png)
   Fig (T3c) 

3. AI-Generated Description

Prompt used:

"Explain VirtualBox and OpenWRT in simple English for a first-year IT student. Describe what each one is, what it is used for, and how they work together. Keep the explanation short and easy to understand."

AI-generated description:

VirtualBox is a virtualisation program that allows users to create and run virtual computers on their physical computers. It helps users install and test different operating systems without affecting their main system.

OpenWRT is a free, open-source operating system based on Linux. It is mainly used in routers and networking devices to manage internet connections, network traffic, firewall settings and other networking functions.

In this tutorial, VirtualBox provides the virtual computer, while OpenWRT is the operating system running inside it.

4. Comparison and Comments

My description and the AI-generated description explain the same basic idea. I explained VirtualBox as software that creates a virtual computer and OpenWRT as a Linux operating system used for networking devices. The AI-generated description used some technical words such as virtualisation and network traffic, which made it more detailed. My description was shorter and used simpler words. Both descriptions helped me understand how VirtualBox and OpenWRT work together.

# TASK 4 Browse to OpenWRT Websites

![openwrt](./images/week2-task4-openwrt.png)

Fig (T4a) OpenWRT

# System Details:

Hostname: Openwrt
Model: innotek GmbH VirtualBox
Architecture: 12th Gen Intel(R) Core(TM) i5-1240p
Target Platform: x86/64
Kernel Version: 5.10.161

![Openwrt system](./images/week2-task4-system.png)

Fig (T4b) System Details

# Network Details:

Protocol: DHCP client
Address: 10.0.3.15/24
Gateway: 10.0.3.2
DNS 1: 192.168.1.1

![Openwrt network](./images/week2-task4-network.png)

Fig (T4c) Network Details





