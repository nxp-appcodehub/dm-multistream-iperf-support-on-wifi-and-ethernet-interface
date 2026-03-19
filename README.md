# NXP Application Code Hub
[<img src="https://mcuxpresso.nxp.com/static/icon/nxp-logo-color.svg" width="100"/>](https://www.nxp.com)

## Multistream iperf support on wifi and ethernet interface
This is a demo example to showcase the iPerf running simulteneously on Ethernet and Wi-Fi interfaces on RD-RW612-BGA.

#### Boards: RD-RW612-BGA
#### Categories: Wireless Connectivity, Networking
#### Peripherals: ETHERNET, SDIO, UART
#### Toolchains: MCUXpresso IDE

## Table of Contents
1. [Software](#step1)
2. [Hardware](#step2)
3. [Setup](#step3)
4. [Results](#step4)
5. [FAQs](#step5) 
6. [Support](#step6)
7. [Release Notes](#step7)

## 1. Software<a name="step1"></a>
- [MCUXpresso 11.9.0 or newer.](https://nxp.com/mcuxpresso)
- [SDK version 25.12.00 for RD-RW612-BGA] (https://mcuxpresso.nxp.com/en/select)

## 2. Hardware<a name="step2"></a>
- [RW612BGA](https://www.nxp.com/products/wireless-connectivity/wi-fi-plus-bluetooth-plus-802-15-4/wireless-mcu-with-integrated-tri-radio-1x1-wi-fi-6-plus-bluetooth-low-energy-5-4-802-15-4:RW612)
![](images/RW612_platform.jpg)

## 3. Setup<a name="step3"></a>

### 3.1 Step 1
1. Open MCUXpresso IDE, in the Quick Start Panel, choose Import from Application Code Hub

![](images/import_project_1.png)

2. Enter the demo name in the search bar.

![](images/import_project_2.png)

3. Click Copy GitHub link, MCUXpresso IDE will automatically retrieve project attributes, then click Next>.

![](images/import_project_3.png)

4. Select main branch and then click Next>, Select the MCUXpresso project, click Finish button to complete import.

![](images/import_project_4.png)

### 3.2 Prepare demo
1. Connect a USB type micro B cable between the PC host and the USB port on the RW612BGA board.											  
![](images/connection.jpg)

2. Connect Ethernet cable to the Ethernet slot of RW612BGA board.

3.  Open a serial terminal with the following settings:
    - 115200 baud rate
    - 8 data bits
    - No parity
    - One stop bit
    - No flow control

4.  Download the program to the target board.
5.  Either press the reset button on your board or launch the debugger in your IDE to begin running the demo.

### 3.3 Run Demo
1. Run iPerf Server.
	- Connect RW612 with external STA.
		wlan-add abc ssid <SSID> wpa2 <Password>
		wlan-connect abc
	- Run the iPerf server with following command.
		iperf -s -B 0.0.0.0
		
2. Run iPerf Client.
	- Connect RW612 with external STA.
		wlan-add abc ssid <SSID> wpa2 <Password>
		wlan-connect abc
	- Run the iPerf client for Ethernet interface with following command.
		iperf -c 192.168.1.6 -t 10
	- Run the iPerf client for Wi-Fi interface with following command.
		iperf -c 192.168.0.186 -t 10

## 4. Results<a name="step4"></a>
1. On server side, below logs are shown.
	IPERF initialization successful
	# New TCP client (settings flags 0xc0010078)
	 client requested transmission after end of test
	 -------------------------------------------------
	 TCP_DONE_SERVER (RX)
	 Local address : 192.168.1.2  Port 5001
	 Remote address : 192.168.1.6  Port 51012
	 Bytes Transferred 86769724
	 Duration (ms) 10028
	 Bandwidth (Mbitpsec) 69.22

	 client requested transmission after end of test
     -------------------------------------------------
	 TCP_DONE_SERVER (RX)
	 Local address : 192.168.0.113  Port 5001
	 Remote address : 192.168.0.186  Port 39506
	 Bytes Transferred 17694780
	 Duration (ms) 10181
	 Bandwidth (Mbitpsec) 13.90

2. On Client side, below logs are shown.
	IPERF initialization successful	
	# -------------------------------------------------
	 TCP_DONE_CLIENT (TX)
	 Local address : 192.168.1.2  Port 49153
	 Remote address : 192.168.1.6  Port 5001
	 Bytes Transferred 88236336
	 Duration (ms) 10000
	 Bandwidth (Mbitpsec) 70.59
	
	iperf -c 192.168.0.186 -t 10
	IPERF initialization successful
	
	# -------------------------------------------------
	 TCP_DONE_CLIENT (TX)
	 Local address : 192.168.0.113  Port 49154
	 Remote address : 192.168.0.186  Port 5001
	 Bytes Transferred 14775024
	 Duration (ms) 10008
	 Bandwidth (Mbitpsec) 11.81

*For training content you would usually refer the reader to the training workbook here.*

#### Project Metadata

<!----- Boards ----->
[![Board badge](https://img.shields.io/badge/Board-RD&ndash;RW612&ndash;BGA-blue)]()

<!----- Categories ----->
[![Category badge](https://img.shields.io/badge/Category-WIRELESS%20CONNECTIVITY-yellowgreen)](https://github.com/search?q=org%3Anxp-appcodehub+wireless_connectivity+in%3Areadme&type=Repositories)
[![Category badge](https://img.shields.io/badge/Category-NETWORKING-yellowgreen)](https://github.com/search?q=org%3Anxp-appcodehub+networking+in%3Areadme&type=Repositories)

<!----- Peripherals ----->
[![Peripheral badge](https://img.shields.io/badge/Peripheral-ETHERNET-yellow)](https://github.com/search?q=org%3Anxp-appcodehub+ethernet+in%3Areadme&type=Repositories)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-SDIO-yellow)](https://github.com/search?q=org%3Anxp-appcodehub+sdio+in%3Areadme&type=Repositories)
[![Peripheral badge](https://img.shields.io/badge/Peripheral-UART-yellow)](https://github.com/search?q=org%3Anxp-appcodehub+uart+in%3Areadme&type=Repositories)

<!----- Toolchains ----->
[![Toolchain badge](https://img.shields.io/badge/Toolchain-MCUXPRESSO%20IDE-orange)](https://github.com/search?q=org%3Anxp-appcodehub+mcux+in%3Areadme&type=Repositories)

Questions regarding the content/correctness of this example can be entered as Issues within this GitHub repository.

>**Warning**: For more general technical questions regarding NXP Microcontrollers and the difference in expected functionality, enter your questions on the [NXP Community Forum](https://community.nxp.com/)

[![Follow us on Youtube](https://img.shields.io/badge/Youtube-Follow%20us%20on%20Youtube-red.svg)](https://www.youtube.com/NXP_Semiconductors)
[![Follow us on LinkedIn](https://img.shields.io/badge/LinkedIn-Follow%20us%20on%20LinkedIn-blue.svg)](https://www.linkedin.com/company/nxp-semiconductors)
[![Follow us on Facebook](https://img.shields.io/badge/Facebook-Follow%20us%20on%20Facebook-blue.svg)](https://www.facebook.com/nxpsemi/)
[![Follow us on Twitter](https://img.shields.io/badge/X-Follow%20us%20on%20X-black.svg)](https://x.com/NXP)

## 5. Release Notes<a name="step7"></a>
| Version | Description / Update                           | Date                        |
|:-------:|------------------------------------------------|----------------------------:|
| 1.0     | Initial release on Application Code Hub        | June 26<sup>th</sup> 2025 |

<small> <b>Trademarks and Service Marks</b>: There are a number of proprietary logos, service marks, trademarks, slogans and product designations ("Marks") found on this Site. By making the Marks available on this Site, NXP is not granting you a license to use them in any fashion. Access to this Site does not confer upon you any license to the Marks under any of NXP or any third party's intellectual property rights. While NXP encourages others to link to our URL, no NXP trademark or service mark may be used as a hyperlink without NXP’s prior written permission. The following Marks are the property of NXP. This list is not comprehensive; the absence of a Mark from the list does not constitute a waiver of intellectual property rights established by NXP in a Mark. </small> <br> <small> NXP, the NXP logo, NXP SECURE CONNECTIONS FOR A SMARTER WORLD, Airfast, Altivec, ByLink, CodeWarrior, ColdFire, ColdFire+, CoolFlux, CoolFlux DSP, DESFire, EdgeLock, EdgeScale, EdgeVerse, elQ, Embrace, Freescale, GreenChip, HITAG, ICODE and I-CODE, Immersiv3D, I2C-bus logo , JCOP, Kinetis, Layerscape, MagniV, Mantis, MCCI, MIFARE, MIFARE Classic, MIFARE FleX, MIFARE4Mobile, MIFARE Plus, MIFARE Ultralight, MiGLO, MOBILEGT, NTAG, PEG, Plus X, POR, PowerQUICC, Processor Expert, QorIQ, QorIQ Qonverge, RoadLink wordmark and logo, SafeAssure, SafeAssure logo , SmartLX, SmartMX, StarCore, Symphony, Tower, TriMedia, Trimension, UCODE, VortiQa, Vybrid are trademarks of NXP B.V. All other product or service names are the property of their respective owners. © 2021 NXP B.V. </small>