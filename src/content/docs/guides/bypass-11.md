---
title: Windows 11 Local Account Setup 
sidebar:
    hidden: false
parent: General Guides
has_children: false
pagefind: true
last_modified_date: 2025-04-12
---

After you have installed Windows 11, you will enter the Out-Of-The-Box experience (a.k.a OOBE). From here, you can simply follow the prompts on screen and setup Windows. 

However, there are certain cases where you'll need to bypass the network requirements or the account requirements (i.e. you have no internet or no Microsoft account). In these cases, you need to make a local account and follow the steps shown below. The process will differ based on whether you have the Home edition or Pro edition.

## Bypassing network requirements 
For both editions, it is recommended to follow these steps at the beginning of the OOBE. (See image) 

![win11-bypass0.webp](../../../assets/install-11/win11-bypass0.webp)

1. Press Shift + F10 to open a Command Prompt (a.k.a CMD) window.
     - You might need to click on the new window in order to focus the window and type in it.
2. Type in `OOBE\BYPASSNRO` and press Enter.

     ![win11-bypass1.webp](../../../assets/install-11/win11-bypass1.webp)

4. The system will now reboot, and restart the OOBE process. 

5. Follow the prompts that pop-up. 

    Hopefully, running this command gives you the option of "I don't have internet" when you reach this screen. (See image)

![win11-network.webp](../../../assets/install-11/win11-network.webp)

Alternatively, this method can be skipped entirely by creating a [local account instead](#creating-a-local-account---both-home-and-pro-editions).

## Bypassing Microsoft account requirements
If you don't have a Microsoft account, or don't want to log into one, follow the steps shown below.

### Creating a Local Account - Both Home and Pro editions
If you have reached this screen and have done the steps in the previous section, follow these steps: 

![win11-msft_acc_login.webp](../../../assets/install-11/win11-msft_acc_login.webp)

1. Press Shift + F10 to open a Command Prompt (a.k.a CMD) window.
     - You might need to click on the new window in order to focus the window and type in it.

2. Type in `start ms-cxh:localonly` and press ENTER

     ![win11-bypass1.png](../../../assets/install-11/win11-bypass1.png)
     ![win11-bypass2.png](../../../assets/install-11/win11-bypass2.png)

3. Proceed to create a local account.

### Home edition - Dumping network configuration
If you have reached this screen and have done the steps in the previous section, follow these steps: 

![win11-msft_acc_login.webp](../../../assets/install-11/win11-msft_acc_login.webp)

1. Press Shift + F10 to open a CMD window.
     - You might need to click on the new window in order to focus the window and type in it. 

2. Type in `ipconfig /release`and press Enter. 

     ![win11-home-acc-bypass1.webp](../../../assets/install-11/win11-home-acc-bypass1.webp)

     This basically resets the current network configuration, and forces the setup to work in offline-only mode temporarily.

3. Focus back onto the OOBE screen. 

4. Click the back arrow in the top left corner. 

     ![win11-home-acc-bypass2.webp](../../../assets/install-11/win11-home-acc-bypass2.webp)

Afterwards, follow the steps as laid out in [Bypassing network requirements](#bypassing-network-requirements).

### Pro edition - Domain Join bypass
Pro Edition has an simple method of bypassing the Microsoft account requirement. 

If you reached this screen seen below, follow these steps: 

![win11-pro-acc.webp](../../../assets/install-11/win11-pro-acc.webp)

1. Click on "Set up for work or school". 

     ![win11-pro-acc-bypass1.webp](../../../assets/install-11/win11-pro-acc-bypass1.webp)


2. Click on "Sign-in options". 

     ![win11-pro-acc-bypass2.webp](../../../assets/install-11/win11-pro-acc-bypass2.webp)


3. Click on "Domain join instead".

     ![win11-pro-acc-bypass3.webp](../../../assets/install-11/win11-pro-acc-bypass3.webp)

## End result
Following these steps should bring you to the local account creation screen. (See image) 

![win11-local-acc.webp](../../../assets/install-11/win11-local-acc.webp)


From there, you can continue through the OOBE process and setup Windows with a local account. 

## Installing network drivers
Now that windows is successfully set up, you're likely missing networking drivers still. Don't worry, there's a few ways to get them! 

### Ethernet
If you have access to ethernet, this is the easiest option. Once connected, just run Windows Update or visit your motherboards driver page to install the drivers.

### USB drive
In the event ethernet is unavailable, you can use a USB drive to get the drivers to your main PC instead.

**1. Finding motherboard model**

If you already know your motherboard model/device name, you can skip this step.\
Otherwise, press the Windows key + R to open the `Run` dialog. Then type `msinfo32` and press enter. Once it loads, look at `BaseBoard Product` to find the motherboard model on desktop. For laptops, OEMs and mini PCs, look at `System Model` to find the device name.

![11-bypass-moboid.webp](../../../assets/install-11/11-bypass-moboid.webp)

**2. Installing the driver**

Once you find the name, search up "(device name) drivers" on a separate device. From there, click on your manufacturers website and locate the networking drivers for download, usually labeled LAN, WLAN, wireless, Wi-Fi etc.

Once you downloaded the files, simply transfer them to the USB and plug said USB into your main system. The USB should then pop up in file explorer, where you can then run the installer.

### USB Tethering
If the last 2 methods are not feasible, you can always use mobile USB tethering as a temporary pseudo-ethernet!

> [!IMPORTANT] Important
>
> Due to the way Apple designs iOS and Windows compatibility, USB tethering isn't possible without the use of extra software.