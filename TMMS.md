# Trend Micro Mobile Security for Enterprise

   * Supports **latest iOS** and **Android**operating systems.
   * **Scheduled or manual component updates** ensure up-to-date pattern, security policies, and program versions
   * **Logon authentication** prevents unauthorized access to mobile devices
   *  **Uninstallation protection** using a preset password
   *  Award-winning **anti-malware scanning** technology for mobile malware threats
   *  **Web Security** ensures safe Internet browsing
   *  **SMS filtering** blocks unwanted text messages
   *  **Call filtering** blocks calls from unwanted and anonymous callers
   *  Comprehensive **logs** track _scan results_, _security threats found_, _text messages_ and _calls filtered_, and other events
   *  Enables the administrator to:
      *  _provision_ Wi-Fi settings and control various features on mobile devices
      * enforce password authentication and configure password complexity
      * allow or block the installation of certain applications on mobile devices
      * create a list of apps for the users to install on mobile devices through Enterprise Applications
      * lock, locate, or wipe the data off mobile devices remotely
      * authenticate a batch of mobile devices using their IMEI numbers and/or Wi-Fi MAC addresses.
   *  Supports **full integration** with TMCM 7.0.
   *  Supports **scanning mobile devices** for the following:
      * malicious SSL certificates
      * malicious iOS profiles (iOS only)
      * network traffic decryption
      * unsafe access points (Wi-Fi)
      * developer options and USB debugging (Android only)
      * modified applications
   *  Introduces **new widgets**, **administrator notifications** and **reports ** for _malicious SSL certificate_, _malicious iOS profile_, _network traffic decryption_, _unsafe access point_ (Wi-Fi), _developer options_, **USB debugging**, _modified applications_, and _rooted/jailbroken_ mobile devices.

   *  Introduces an **approved list** for administrators to add the applications that are detected as malware, vulnerable, privacy risk or modified applications, as safe to allow the installation of such applications on mobile devices.


## Updates
### Trend Micro  Mobile Security for Enterprise 9.8 SP3
   New:
   * **Integrated with Trend Micro Apex Central** and supports **Security Scan mode with Apex Central**.
   * **Integrated with BlackBerry UEM** mobile device management solution and provides **security scan for Android and iOS** mobile devices.
   * Fixes some known bugs.

### Trend Micro Mobile Security for Enterprise 9.8 SP2 Patch 1
### Trend Micro Mobile Security for Enterprise 9.8 SP2
### Trend Micro Mobile Security for Enterprise 9.8 SP1
### Trend Micro Mobile Security for Enterprise 9.8
### Trend Micro Mobile Security for Enterprise 9.7 Patch 3
### Trend Micro Mobile Security for Enterprise 9.7 Patch 2
### Trend Micro Mobile Security for Enterprise 9.7


* Questions
- What is need to see all IOS devices in TMCM/Apex Central?
- How to integrate with Airwatch?
- Retriction Airwatch / Cloud Communication Server


## System requirements

   * **Mobile Security Management Server**:
      * Hardware
         * CPU: 1GHz Intel(TM) Pentium(TM) processor or equivalent
         * RAM: At least 1GB
         * Disk space: 400MB
      * Platform: Windows 2019/2016/2012 R2/2012/2008 R2/2008 (Recommended: 2012 or 2012 R2)
      * SQL Server: 2017/2017 Express/2016/2016 Epress/2014/2014 Express/2012/2012 Express/2008 R2/2008 R2 Express/ 2008/2008 Express

   *  **Mobile Security Communication Server**:
      * Hardware
         * CPU: 1GHz Intel(TM) Pentium(TM) processor or equivalent
         * RAM: At least 1GB
         * Disk space: 400MB
      * Platform: Windows 2019/2016/2012 R2/2012/2008 R2/2008 (Recommended: 2012 or 2012 R2)

   *  **Mobile Security Exchange Connector**:
      * Hardware
         * CPU: 1GHz Intel(TM) Pentium(TM) processor or equivalent
         * RAM: At least 1GB
         * Disk space: 200MB
      * Platform: Windows 2012 R2/2012/2008 R2/2008 (Recommended: 2012 or 2012 R2)

   *  **Mobile Device**
      * iOS: 13.x, 12.x, 11.x, 10.x, 9.x, 8.x 7.x, 6.x (Space: 3 MB min)
      * Android: 10.0 (Q), 9.0 (Pie), 8.0 (Oreo), 7.1/7.0 (Nougat), 6.0 (Marshmallow), 5.1/5.0 (Lollipop), 4.4 (KitKat), 4.3/4.2/4.1 (Jelli Bean), 4.0 Ice (Cream Sandwich) (Storage Space: 8MB minimum)

## Topology / Deployment

Mobile Security for Enterprise consists of four components:
   * Mobile Security Management Server
   * Mobile Security Communication Server
   * Exchange Connector
   * Mobile Device Agents (the Mobile Security clients)

`_**Depending on your network topology and needs, you may install the necessary components only.**_`

**Mobile Security Management Server**
allows you to control Mobile Device Agents from the administration Web console. 
Once mobile devices are enrolled with the server, you can configure Mobile Device Agent policies and perform updates.

**Mobile Security Communication Server**
handles communications between the Mobile Security Management Server and Mobile Device Agents.
Mobile Device Agents can connect to the public IP address of the Communication Server.

**Mobile Security for Enterprise**
supports two types of Communication Servers: 
_Local Communication Server_ (which is installed in the local network) and 
the _Cloud Communication Server_ (which is installed in the cloud and maintained by Trend Micro.

**Exchange Connector**
if you want to manage Android or iOS mobile devices that use Exchange ActiveSync service.

**Mobile Device Agent** (Mobile Security Client) 
Install the Mobile Device Agent (the Mobile Security client program) on supported platforms using one of the following methods:
   * _Email notification_
   *_ Manual installation_


## Installation

### Preinstallation


### Installation

### Notes
   * On a web browser where you have accessed Trend Micro Mobile Security web console, clear the web browser cache after upgrading to Mobile Security 9.8 SP3.
   * Trend Micro cannot guarantee compatibility between Mobile Security and file system encryption software. 
Software products that offer similar features, such as anti-malware scanning, SMS management, and firewall protection, may also be incompatible with Mobile Security. 
You may be prompted to uninstall these software products before you can install Mobile Security on your mobile device.

### Installation Order
