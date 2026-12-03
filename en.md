---
layout: default
lang: en
article: true
last_modified_at: 2026-12-03
title: "HP ENVY 6520e / 6500e Wi-Fi fix: USB firmware update and Windows 11 driver"
description: "My HP ENVY 6520e detected zero Wi-Fi networks. I restored printing and scanning by assigning HP Smart Universal Printing (USB Group 3) and updating firmware over USB."
permalink: /en.html
---
# HP ENVY 6520e / 6500e Wi-Fi fix: USB firmware update and Windows 11 driver

[English](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/en.html) · [Polski](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/pl.html) · [Italiano](https://badylu.github.io/hp-envy-6500e-wifi-firmware-fix/it.html)
PRACTICAL GUIDE  •  WINDOWS 11  •  6 STEPS

My printer could not detect any networks, kept losing its connection, and the HP app could not complete setup. After two days of troubleshooting, I got wireless printing and scanning working without changing my ASUS router settings.

In short: USB cable → HP driver → firmware update → Wi-Fi → manually add the printer on other computers.

## 1. I identified the problem

I printed a Wi-Fi test report. The printer detected 0 networks, even though its Wi-Fi self-test passed. Unplugging it for about a minute restored the connection only briefly. Resetting the settings and using the HP app did not help.

![HP app setup error on my phone.](images/figure-01.png)

*1. HP app setup error on my phone.*

![Pre-fix report: 0 Wi-Fi networks detected.](images/figure-02.png)

*2. Pre-fix report: 0 Wi-Fi networks detected.*

At that point I could not tell whether the cause was hardware, firmware or router compatibility.

STEP 2 / 6

## 2. I connected USB and downloaded the files

I needed a Windows 11 (x64) PC, a standard USB A–B printer cable and access to HP’s official website. No USB cable was included in my box.

1.  I connected the printer to my PC and printed a Windows test page. Printing worked on USB001, but the HP firmware updater could not detect the device.

2.  On HP’s website I selected my model and Windows 11. I downloaded the EasyStart offline package and the firmware updater.

[Official HP ENVY 6500e driver download page](https://support.hp.com/us-en/drivers/hp-envy-6500e-all-in-one-printer-series/2101795617)

![HP downloads: offline package and firmware (2 Dec 2026).](images/figure-03.png)

*3. HP downloads: offline package and firmware (2 Dec 2026).*

### Files I used

Offline driver: EasyStart 61.0.1959 (29 Apr 2024, 324.5 MB).

Firmware: 6.22.5.30 (20 Nov 2026, 114.6 MB). File: Envy_6500_6500e_DJPIA_6500_6.22.5.30.exe.

3.  I closed the updater, unplugged USB, installed the offline package, reconnected the cable as instructed by the installer, and restarted the PC.

Installing the HP package alone was not enough. Windows still used Microsoft IPP Class Driver, and the updater could not detect the printer.

STEP 3 / 6  •  CRITICAL STEP

## 3. I manually changed the driver

I did not need to remove the printer or use PowerShell. I changed the driver directly in Printer properties.

1.  Windows Settings → Bluetooth & devices → Printers & scanners → HP ENVY 6500e series → Printer properties.

2.  On the Advanced tab, I opened the Driver list and selected HP Smart Universal Printing (USB Group 3). I clicked Apply and OK.

![Driver list: I selected HP’s USB driver, not the driver for my old ENVY 6000.](images/figure-04.png)

*4. Driver list: I selected HP’s USB driver, not the driver for my old ENVY 6000.*

3.  I printed a test page. It confirmed the HP driver name, version 4.1.1.2878 and operation on USB001.

![Part of the test page after manually changing the driver.](images/figure-05.png)

*5. Part of the test page after manually changing the driver.*

If the correct driver is missing, I first install the HP package for my model. I do not select a random driver for a different printer.

STEP 4 / 6

## 4. I updated the firmware over USB

1.  I closed the HP app and ran the downloaded updater as administrator. After the driver change, it finally detected my printer on USB001.

![The updater recognised the correct model and read the old firmware version.](images/figure-06.png)

*6. The updater recognised the correct model and read the old firmware version.*

2.  I selected only my printer. When prompted to authenticate (custom password), I entered the PIN from the physical printer label. This is not the Wi-Fi or HP account password.

3.  I clicked Update. I kept power and USB connected, left the updater open and prevented the PC from going to sleep.

![HP message confirming that the firmware update succeeded.](images/figure-07.png)

*7. HP message confirming that the firmware update succeeded.*

4.  After the update finished and the printer restarted, I closed the tool, unplugged USB and checked the new firmware version.

Before: 6.22.4.100-202512022241. After: 6.22.5.30-202608211129. I use the current package for my model from HP’s official site, not a random download directory.

STEP 5 / 6

## 5. I checked Wi-Fi after the update

After restarting, the printer reconnected to its saved 5 GHz-2 network. I did not change any ASUS settings or switch the printer to 2.4 GHz.

![Post-update report: new firmware, connection and 35 detected networks.](images/figure-08.png)

*8. Post-update report: new firmware, connection and 35 detected networks.*

### What I confirmed in reports and actual tests

- 35 networks detected instead of 0; Wi-Fi and internet connected.

- The printer received an IP address from the router and used channel 100 (5 GHz).

- The HP app completed diagnostics without finding problems. Printing and scanning from the PC worked without the cable.

- I added the printer in the HP app on my Samsung phone and printed a report.

![HP app after the fix: “Diagnosis complete. No problems found.”](images/figure-09.png)

*9. HP app after the fix: “Diagnosis complete. No problems found.”*

Note: the report still recorded a failed automatic firmware update check. This did not prevent printing; long-term stability had not yet been confirmed.

STEP 6 / 6  •  IMPORTANT FOR EVERY PC

## 6. I added the printer on other devices

There was another surprise. Even after the printer was online, the HP app on my other PCs reported missing drivers. I had to add them manually. A working printer on one PC does not install drivers on the others.

### What I do on each additional PC

1.  I connect the PC to the same local network. I do not reset the printer’s Wi-Fi or update its firmware again.

2.  I download and install the correct HP drivers if the app reports they are missing. I select a network connection, not USB.

3.  In Windows 11, I open Settings → Bluetooth & devices → Printers & scanners → Add device. I select the detected HP ENVY 6500e.

4.  If it is not listed, I choose manual addition and enter the current printer IP address from its network report. If needed, I select a compatible network driver; USB Group 3 was needed for the wired update procedure.

5.  I print a test page and check scanning in the HP app. I can remove the old USB printer entry once I confirm that network printing works.

![Windows 11: where to add a device. Screenshot from the repair PC, not an additional PC.](images/figure-10.png)

*10. Windows 11: where to add a device. Screenshot from the repair PC, not an additional PC.*

**Follow-up (2 December 2026, 21:39):** I installed the printer on a second PC and confirmed that it worked. This adds another successful installation to my tests; long-term connection stability is still under observation.

### My conclusion

The firmware update restored network functions on my unit. This does not prove that every similar case has the same cause. If the printer still loses its connection after updating, I would consider returning it or making a warranty claim rather than resetting it repeatedly.

### My assessment of HP’s approach

I could not find a complete guide on HP’s website covering Wi-Fi failure, driver assignment, firmware updates and network setup. HP recommends USB updates when connectivity fails, yet no cable came in my box. I also question the quality of the factory firmware: only an update restored network functions. I expect reliable software, a clear recovery procedure and the cable needed to carry it out.

### Sources and limitations

[HP — firmware updates (including USB)](https://support.hp.com/ca-en/document/ish_1776648-1643972-16)

[Microsoft — adding a printer in Windows](https://support.microsoft.com/en-us/windows/hardware/printer/add-or-install-a-printer-in-windows)

[Microsoft — installing printer drivers](https://support.microsoft.com/en-us/windows/hardware/printer/download-and-install-the-latest-printer-drivers)

Screenshots are from my troubleshooting on 1–2 Dec 2026; they are cropped and identifying details permanently masked. They show the original Polish UI. The steps for other PCs describe the recommended procedure; I have no separate screenshots from those computers.
