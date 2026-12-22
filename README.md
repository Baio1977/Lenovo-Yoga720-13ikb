[![Build OpenCore EFI & Release](https://github.com/Baio1977/Lenovo-Yoga720-13ikb/actions/workflows/main.yml/badge.svg)](https://github.com/Baio1977/Lenovo-Yoga720-13ikb/actions/workflows/main.yml)

[![](https://img.shields.io/badge/EFI-Release-informational?style=flat&logo=apple&logoColor=white&color=9debeb)](https://github.com/Baio1977/EFI-Varie-Hackintosh)
[![](https://img.shields.io/badge/Telegram-HackintoshLifeIT-informational?style=flat&logo=telegram&logoColor=white&color=5fb659)](https://t.me/HackintoshLife_it)

# Lenovo-Yoga720-13ikb

![Yoga720](./Screenshot/1.jpg)

![Yoga720](./Screenshot/2.jpg)

## Specification:

- CPU: Intel® Core™ i7-8550U (Kaby Lake-r)
- Memory: 16GB DDR4-2400
- Harddrive: 500GB PCIe-NVMe M.2 SSD
- GPU: Intel UHD 620
- WLAN: Intel dual-band 8265 Wireless 802.11ac (2 x 2) & Bluetooth 4.1
- Audio: Realtek HDA ALC236
- Thunderbolt 3 Alpine Ridge
- SD Card Reader
- Headphone / mic combo 

## BIOS 1YCN40WW(V2.07) Settings:

The bios must be properly configured prior to installing macOS.
In Security menu, set the following settings:

-  `Virtualization > Intel Virtualization Technology`: must be **Enabled**
-  `Virtualization > Intel VT-d Feature`: must be **Enabled**
-  `Secure Boot > Secure Boot`: must be **Disabled**
-  `Intel SGX -> Intel SGX Control`: must be **Disabled**
    
## Working:

- Audio (ALC236)
- GPU acceleration
- Intel Wireless / Bluetooth
- Native CPU power management
- SD card reader
- HDMI video and sound 
- Thunderbolt JHL6340 Alpine Ridge Work whit HotPlug 
   
## Not Work:

## SSDT Full Hack

![Yoga720](./Screenshot/3.png)
![Yoga720](./Screenshot/4.png)

## ReYogaSMC Panel

![Yoga720](./Screenshot/5.jpg)
![Yoga720](./Screenshot/6.jpg)
![Yoga720](./Screenshot/7.jpg)

## Credits

- [robi62](https://github.com/robi62) for having made his Laptop Yoga available for all relevant developments
- [GenI2C](https://github.com/Baio1977/GenI2C) using the app was crucial for enabling the trackpad and touchpad.
- [Apple](https://apple.com) for macOS.
- [Acidanthera](https://github.com/acidanthera) for OpenCore and all the lovely hackintosh work.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/icelake.html) For great and detailed guides.
- [Hackintoshlifeit](https://github.com/Hackintoshlifeit) Support group for installation and post installation.
