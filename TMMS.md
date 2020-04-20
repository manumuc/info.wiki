# Information
   * Documentation: https://docs.trendmicro.com
   * Data Disclosure Note: https://success.trendmicro.com/data-collection-disclosure#TMMS-Ent
   * Agent Feature Version 9.8 SP3 list see: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Main-Mobile-Device-A.html#GUID-888AF93D-4D8E-4652-AE52-946583933FCD, https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Supported-Mobile-Dev.html#GUID-1E922E2D-FEB5-4297-82CF-48DDAC2ED155
   * Trend Micro Update Center: https://www.trendmicro.com/download
   * Knowledge Base Trend Micro: https://success.trendmicro.com
   * Integrate with MDM: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Integrating-with-Oth.html#GUID-C9BFB3D5-B928-4639-B130-E65056438FF6

# Features

   * Agent Feature Version 9.8 SP3 list see: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Main-Mobile-Device-A.html#GUID-888AF93D-4D8E-4652-AE52-946583933FCD
https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Supported-Mobile-Dev.html#GUID-1E922E2D-FEB5-4297-82CF-48DDAC2ED155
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

   * Full Version Deployment Mode) or Security Scan

   * Machine Learning in Trend Micro Mobile Security (Predictive Machine Learning): Trend Micro Predictive Machine Learning uses advanced machine learning technology to correlate threat information and perform in-depth file analysis to detect emerging unknown security risks through digital DNA fingerprinting, API mapping, and other file features. 
Predictive Machine Learning is a powerful tool that helps protect your environment from unidentified threats and zero-day attacks.
After detecting an unknown or low-prevalence file, Mobile Security scans the file using the next generation mobile engine to extract file features and sends the report to the Predictive Machine Learning engine, hosted on the Trend Micro Smart Protection Network. Through use of malware modeling, Predictive Machine Learning compares the sample to the malware model, assigns a probability score, and determines whether the file is malicious or not. Mobile Security can prevent the affected file from installation and remind user to uninstall or remove it.


# Updates
## Trend Micro  Mobile Security for Enterprise 9.8 SP3
   New:
   * **Integrated with Trend Micro Apex Central** and supports **Security Scan mode with Apex Central**.
   * **Integrated with BlackBerry UEM** mobile device management solution and provides **security scan for Android and iOS** mobile devices.
   * Fixes some known bugs.

## Trend Micro Mobile Security for Enterprise 9.8 SP2 Patch 1
## Trend Micro Mobile Security for Enterprise 9.8 SP2
## Trend Micro Mobile Security for Enterprise 9.8 SP1, March 2018
## Trend Micro Mobile Security for Enterprise 9.8, November 2017
## Trend Micro Mobile Security for Enterprise 9.7 Service Pack 3, June 2017
## Trend Micro Mobile Security for Enterprise 9.7 Service Pack 2,
## Trend Micro Mobile Security for Enterprise 9.7 Service Pack 1, May 2016  
## Trend Micro Mobile Security for Enterprise 9.7 Patch 3, June 2017
## Trend Micro Mobile Security for Enterprise 9.7 Patch 2
## Trend Micro Mobile Security for Enterprise 9.7
## Mobile Security for Enterprise 9.6, March 2016
## Mobile Security for Enterprise 9.5, September 2015
## Mobile Security for Enterprise 9.3, June 2015
## Mobile Security for Enterprise 9.2, March 2015
## Mobile Security for Enterprise 9.1, December 2014
## Mobile Security for Enterprise 9.0, July 2013
## Mobile Security for Enterprise 8.0, June 2012
## Mobile Security for Enterprise 7.1, December 2011
## Mobile Security for Enterprise 7.0, June 2011


# Questions
- What is need to see all IOS devices in TMCM/Apex Central?
- is the APN key needed:
APNs Certificate
Full Version deployment mode: yes, Security Scan deployment mode:  with unlisted MDM vendor only.
The Mobile Security Communication Server communicates through the Apple Push Notification Service (APNs) to iOS devices.
Required, if you want to manage iOS mobile devices
- Network information for Cloud Communication Server:
https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Network-Ports-Config_001.html#GUID-C58EA892-E8AB-4FAC-8EE4-52AF92D30A41
- How to integrate with Airwatch?
Deployment: 
see Picture: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/images/AirWatch_integration.jpg
Information: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Integration-with-Air.html#GUID-57CD25AD-6968-441D-904A-1D3931CDF168 
- Account Permission Airwatch: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/AirWatch-Account-Per.html#GUID-7565FD56-3363-4D49-B1C1-7C98B9D830C4
- IOS Deployment: 
See: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Deploying-iOS-Agent.html#GUID-802AF590-9BAD-4860-976F-459460799DDA
![IOS Deployment](https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/images/airwatch_ios_config.jpg)

- Retriction Airwatch / Cloud Communication Server



# System requirements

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

# Topology / Deployment

System components: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Components-of-produc.html#GUID-4E67AB06-A565-4BBE-B6F2-2CACBE116736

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
it supports two types of Communication Servers: 
_Local Communication Server_ (which is installed in the local network) and 
the _Cloud Communication Server_ (which is installed in the cloud and maintained by Trend Micro.
`Note: CCS does not support Active Directory as User authentication method; onlly Enrollment key is supported`

**Exchange Connector**
if you want to manage Android or iOS mobile devices that use Exchange ActiveSync service.

**Mobile Device Agent** (Mobile Security Client) 
To download updates and allow remote management, Mobile Device Agent must enroll to the Mobile Security Management Server. 
Install the Mobile Device Agent (the Mobile Security client program) on supported platforms using one of the following methods:
   * _Email notification_
   *_ Manual installation_


# Installation

## Preinstallation

- Get Full License Key / Activation Key: enables all features, even an old license already expired
Note: After the Evaluation version license expires, all program features will be disabled. Mobile Device Agent will be unable to obtain updates from the server, making anti-malware components susceptible to the latest security risks.

If your license expires, you will need to register the Mobile Security Management Server with a new Activation Code. 

## Installation

## Notes
   * On a web browser where you have accessed Trend Micro Mobile Security web console, clear the web browser cache after upgrading to Mobile Security 9.8 SP3.
   * Trend Micro cannot guarantee compatibility between Mobile Security and file system encryption software. 
Software products that offer similar features, such as anti-malware scanning, SMS management, and firewall protection, may also be incompatible with Mobile Security. 
You may be prompted to uninstall these software products before you can install Mobile Security on your mobile device.

## Installation Order

![Order how to install TMMS System](https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/images/GettingStarted.png)
[Get details for the installation order](https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/c_server_setup_sodm_.html#GUID-04030EAA-FC00-47B8-AB29-0F54CA54DA04)

   1, SQL (if not express from installation
      For using Windows Account: https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Using-Windows-Authen.html#GUID-B42EB91E-0FE7-46F4-A02C-3D7EE11ACA74
   2, Install Management / Administration Web Console

   3, Configure Database Settings

   4, Access the Management console and add Activation Code

   5, (opt) Install Local Communication (if cloud communication server will not be used)
      Get Installation Package from Web Console:  Administration → Communication Server Settings / Common Settings / Local Communication Server /  Click here to download / Install it on the same or dedicated server
      For LCS HA see https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Configuring-Local-Co.html#GUID-9E039EB9-B1C5-43B2-8F44-55F1057F3655

   6, Initial Server Setup
   7, (opt) Exchange Connector

   8, (opt) Integrate with other MDM (supported: AirWatch, MobileIron, Integration with Citrix XenMobile, IBM MaaS360, BlackBerry UEM)
   [See more details](https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Integrating-with-Oth.html#GUID-C9BFB3D5-B928-4639-B130-E65056438FF6)

   9, Verify Mobile Security Configuration 
   10, Security Agents  

# Post Installation Tasks

1, Access the Management / Administration Web Console (if not working in IE make sure that Compatibility Mode is turned off)

Log on to the administration web console using the following URL structure: https://<External_domain_name_or_IP_address>:<HTTPS_port>/mdm/web
`Replace <External_domain_name_or_IP_address> with the actual IP address, and <HTTPS_port> with the actual port number of the Management Server. 
The default User Name for administration web console is root and the Password is mobilesecurity.
the JavaScript is enabled on your browser.
If you are unable to access the administration web console in Windows 2012 using Internet Explorer 10 in Metro mode, verify that the Enhanced Protected Mode option is disabled in Internet Explorer.`
   * Register the Product: 1, CLP - enter Product Code to get the Activation Code
   * Console:  Administration / Administration / Product License and click New Activation Code / Enter Activation code
![Enter the AC](https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/images/ProductLicense.png)
   * Configure security policies for Mobile Device Agents
   * Configure scan settings on a single or multiple mobile devices
   * Group devices into logical groups for easy configuration and management
   * View registration and update information
2, 
# Update Tasks

# Troubleshooting


https://docs.trendmicro.com/all/ent/tmms-ee/v9.8_sp3/en-us/tmms-ee_9.8_sp3_ssdm_olh_server/Troubleshooting.html#GUID-1C049A07-BF8D-41A1-B34C-F735EBA60A1E

# Known Issues
1, The _status of a mobile device_ that is displayed in the Mobile Security server does not switch to "Inactive", even after:
   - the _Android _Mobile Device Agent is uninstalled.
   - the _iOS_ "MDM Enrollment Profile" is removed from the mobile device. This can happen if the Android Mobile Device Agent is uninstalled or the iOS "MDM Enrollment Profile" is removed from the mobile device when it was not connected to the network. As a result, the Mobile Security server keeps displaying the mobile device in the Device list even after the Mobile Security client is uninstalled on the mobile device. However, the mobile device status changes to "Out of Sync".

2, The Exchange ActiveSync provisioning policy does not contain user name and email address information. This happens if the user name or email address is not configured for the iOS mobile device. To resolve this issue, configure the Active Directory from "Administrator > Active Directory Settings", and then add the user from the Active Directory again.

3, Mobile Security is unable to _read the phone number_ from _Android _mobile devices. Mobile Security requires the default Android API to read the phone number from the mobile device. If the mobile device does not use the default Android API, Mobile Security is unable to read the phone number. This can also happen if the phone number is not stored on the operator's database instead of the SIM card.

4, Users are unable to _upgrade from the non-customized application package to a customized application package_. Since the customized and non-customized application packages use different certificates for authentication, the non-customized application package cannot be upgraded to the customized one, or vice versa. To resolve this issue, _manually remove_ Mobile Security from the mobile phone and then install the customized application package.

5, Sometimes the Android or iOS mobile device agents do _not receive the policy update and/or remote lock/wipe/locate instruction_ from the server. If the network connection between the client and the server is not stable, this known issue may occur.

6, Sometimes an _Android_ mobile device using Exchange ActiveSync does not display the _correct status in Exchange ActiveSync Devices tab_ in Mobile Security. This happens if the Mobile Security Management Server is unable to get the correct mobile device identity from the Exchange Server.

7, The Mobile Device Agents are sometimes unable to _connect to the Cloud Communication Server (CCS)_ . The Mobile Device Agents connect with the Cloud Communication Server through the Internet. This known issue may occur if the connection between the mobile device and the Cloud Communication Server is not stable.

8, Microsoft Internet Explorer(TM) crashes while using Trend Micro Mobile Security administration web console. If the Mobile Security administration web console is not closed on Internet Explorer for some time (depending on the memory size), memory leak occurs and causes Internet Explorer to crash. For details, refer to the following link: http://support.microsoft.com/kb/982094/en-us

9, Mobile Security displays the Exchange Connector status as Connected, even when the Exchange Connector is uninstalled from the computer. Moreover, Mobile Security is unable to reinstall the Exchange Connector because the setup program is unable to connect to the Mobile Security server. This happens when the Exchange Connector is uninstalled while it is disconnected from the Mobile Security Management Server. The Management Server is unable to receive the uninstallation notification from the Exchange Connector, and therefore displays the wrong status.
If the Mobile Security displays the Exchange Connector status as Connected, it will not connect to another Exchange Connector. To resolve this known issue:
   1. Log on to the Mobile Security administration web console.
   2. Using the same web browser, open the following URL: https://<server>:<port>/mdm/cgi/web_service.dll?tmms_action=mdm_register_new_connector
   3. Replace <server> and <port> with the actual Mobile Security Management Server host name/IP address and port number.
   4. Press "Enter".  The following message should appear. { "error_code" : 1, "message" : "Success", "timestamp" : xxxxxxxxxx } Where, xxxxxxxxxx displays the current timestamp. After performing the above steps, Mobile Security will reset the Exchange Server Integration settings, and you should be able to install the Exchange Connector.

10, Unable to _access some external web services_ when Trend Micro Mobile Security is deployed in _pure IPv6_ environment. This happens when the external web services do not support IPv6.

11, Unable to _access SMTP server or Active Directory_ when Management Server connects these servers using _IPv6_. The Management Server is unable to access the SMTP Server or Active Directory when using IPv6.

12, Sometimes, _iOS _Mobile Device Agents are _unable to enroll_ with the Mobile Security server. This happens when the SCEP server uses IPv6 numeric address to enroll iOS mobile devices. To resolve this known issue, configure _SCEP using the domain name_ on Mobile Security Web console.

13, Mobile Security is _unable to remove Microsoft Exchange email account_ on some mobile devices. This known issue occurs when performing selective wipe on mobile devices running _Android 5.0 or later_, because of limitations in the operating system.

14, Mobile Security is _unable to run a cloud scan and perform policy updates_ on Android devices that are on battery save mode. This known issue affects devices running on Android _5.0 or later_. When the device is on battery save mode, the network connection is disabled and Mobile Security is unable to run a cloud scan or perform policy updates.

15, Mobile Security is unable to _acquire the Bluetooth MAC addresses_ of mobile devices running _Android 6.0 or later_. This known issue occurs because of limitations on the operating system. As a result, Mobile Security does not display the Bluetooth MAC addresses of affected devices on Mobile Security web console.

16, Mobile Security is unable to _acquire the Wi-Fi MAC addresses or IMEI_ of mobile devices running _Android 7.0 or later_. This known issue occurs because of limitations on the operating system. As a result, Mobile Security does not display the IMEI or Wi-Fi MAC addresses of affected devices on Mobile Security web console.

17, Devices running _Android 7.0 or later_ do not show the _correct encryption status_ when the devices use Pattern mode as screen lock type. This known issue occurs because of limitations on the Android 7.0 operating system.

18, Mobile Security is unable to reset the password of mobile devices running Android 7.0 or later. This known issue occurs because of limitations on the Android 7.0 operating system.

19, Trend Micro Mobile Device Agent can be _disabled for realtime scan_ on _Android 8_. 
This known issue occurs because of limitations on the Android 8.0 operating system. This known issue occurs when performing system setting: Settings -> Apps & Notifications -> App info -> TMMS -> Battery -> Turn OFF Background activity on Android 8. On turning off the background activity, the Mobile Device Agent will be automatically stopped by the operating system, and therefore, cannot perform realtime scan.

20, Trend Micro Mobile Device Agent cannot display _Wi-Fi MAC address_ on _Android_ mobile devices. (limitations on the Android 8.0  operating system. Therefore, the Mobile Device Agent cannot display the Wi-Fi MAC address on the About screen.)

21, Mobile Security does not detect _malicious iOS_ profiles on _iOS 11_ (occurs because of limitations on the iOS 11.0 operating system.
