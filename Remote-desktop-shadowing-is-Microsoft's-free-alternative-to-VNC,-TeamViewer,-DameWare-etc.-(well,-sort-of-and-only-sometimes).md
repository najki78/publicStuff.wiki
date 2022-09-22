# Remote desktop services shadowing (also called shadow session mode)
Remote desktop services shadowing (from now on *Shadowing*) is one of the lesser known [Windows features](https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx) that enables connecting to the remote computer “console” using RDP. 

It allows IT personnel to view (and interact with) the remote desktop while letting the screen visible to the personnel behind the console.
Unlike _mstsc /console_, it does not lock the console view for locally logged on user, letting both local console user and remote user to see the console screen simultaneously.

If you ask _Why not to use Quick Assist or any other remote control tool?_, you ask the right question. 

The key strength of Shadowing though is its **Unattended mode**. When you need to remotely control **unsupervised** machines, without waiting for the user approval to accept the remote control connection. 

Although Shadowing is possible in **Attended mode** as well (requiring remote user approval), due to the complexity of the configuration, instead of Shadowing, I would still recommend Microsoft's Quick Assist free remote control solution.


## When does it make sense to use Shadowing instead of the commercial software?
- When you do not want to lose money on the commercial software
- When you are fine with only core functionality and no additional bells and whistles
- For scenarios benefiting from the Unattended mode (remotely connecting to unsupervised machines with configured autologon, kiosks, machines on the plant shop floor, shared machines etc)



## Operational modes
When enabled, there are two main modes in which Shadowing might operate:
* *Attended* - asking remote computer's console logged on user permission to establish Shadowing
* *Unattended* - not asking for any approval 
> Unattended mode is potentially dangerous from the security perspective, but very useful for the machines with no permanent presence of the user. 

Each of these modes might be configured for **Full Control** or **View Session** only. 


## Pros:
* Free (built in Windows Client OS)
* Built on Remote Desktop Services (even using *mstsc.exe* client to connect) - although (surprisingly) doesn’t use RDP 3389/TCP port for incoming traffic
* Works fine with Windows 10 clients, both AAD joined and Hybrid joined (assuming AD only clients as well, but not having such client for testing)

## Cons:
* **Important:** In unattended mode, Shadowing offers no indication that console is being shadowed (remotely watched) and therefore might only be used on non-sensitive machines where this does not cause a security concern (e.g. shared Windows 10 machines on the shop floor etc)
* In unattended mode, Shadowing requires that *someone* is logged on to the console (if the console is logged off, you can still use traditional *mstsc /console* Remote Desktop, if enabled)
* The console session cannot be locked (you have to ensure lock screen is disabled - proactive remediation script below handles that)
* Access is allowed only to members of local Administrators on the remote machine and/or by granting [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing)
* No additional functionality comparing to 3rd party products (no chat with console user, file transfer etc)
* The feature is unreliable at times (local firewall issue or providing distorted image when Shadowing)


# Implementation
The remaining part of this article focuses on setting up Shadowing using Intune and highly recommend you see [excellent Roman Maximov's Remote Desktop Shadowing summary](https://swarm.ptsecurity.com/remote-desktop-services-shadowing/) before reading further.



## Enabling Shadowing on the remote computer
The scripts below configure Shadowing for the *Full control without user approval* scenario (unattended mode).


> For Attended mode (with user approval), there are few modifications needed to the scripts:
> - changing the `Shadow` registry value from "2" (*Full control without user approval*) to either "1" (*Full control with user’s permission*) or "3" (*View session with user’s permission*),
> - removing `AllowLockScreen` registry key that is disabling Lock screen and
> - removing creation of the scheduled task "Disable Lock Screen" (that ensures the screen is never locked).



### Enabling required services on the Windows client
If you want to enable Shadowing using Intune, you can use these proactive remediations. Apart from enabling Shadowing, the script disables Lock screen functionality. The scripts run in SYSTEM context (Run this script using the logged-on credentials: No). The device has to be restarted after first run of the script to take the changes into effect.
* [GitHub - Proactive remediation - RemoteDesktopShadowing-Enable - Detection](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Detection%20%5Bpublic%5D.ps1)
* [GitHub - Proactive remediation - RemoteDesktopShadowing-Enable - Remediation](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Remediation%20%5Bpublic%5D.ps1)


### Enabling local Windows firewall exceptions
Create a new Microsoft Defender Firewall Rule (in Microsoft Endpoint Manager admin center -> Endpoint security -> Manage - Firewall) with these rules enabled:

1. Name: **Remote Desktop - Shadow (TCP-In) - %SystemRoot%\system32\RdpSa.exe**

> Interface Types: Lan, Wireless

> File Path: %SystemRoot%\system32\RdpSa.exe

> Network Types: FWPROFILETYPEDOMAIN: This value represents the profile for networks that are connected to domains., FWPROFILETYPESTANDARD: This value represents the standard profile for networks. These networks are classified as private by the administrators in the server host. The classification happens the first time the host connects to the network. Usually these networks are behind Network Address Translation (NAT) devices, routers, and other edge devices, and they are in a private location, such as a home or an office. AND FWPROFILETYPEPRIVATE: This value represents the profile for private networks, which is represented by the same value as that used for FWPROFILETYPESTANDARD.

> Direction: The rule applies to inbound traffic.

> "Service Name" has been set to not configured

> "Local Port Ranges" has been set to not configured

> Action: Allow

> Description: Inbound rule for the Remote Desktop service to allow shadowing of an existing Remote Desktop session. (TCP-In)

> Protocol: 6



2. Name: **File and Printer Sharing (SMB-In) - 445/tcp**

> Interface Types: Wireless, Lan

> "File Path" has been set to not configured

> Network Types: FWPROFILETYPEDOMAIN: This value represents the profile for networks that are connected to domains., FWPROFILETYPESTANDARD: This value represents the standard profile for networks. These networks are classified as private by the administrators in the server host. The classification happens the first time the host connects to the network. Usually these networks are behind Network Address Translation (NAT) devices, routers, and other edge devices, and they are in a private location, such as a home or an office. AND FWPROFILETYPEPRIVATE: This value represents the profile for private networks, which is represented by the same value as that used for FWPROFILETYPESTANDARD.

> Direction: The rule applies to inbound traffic.

> "Service Name" has been set to not configured

> "Local Port Ranges" has been set to not configured ---> changed to 445/tcp [2022-08-17 Lubos]

> Action: Allow

> Description: Inbound rule for File and Printer Sharing to allow Server Message Block transmission and reception via Named Pipes. [TCP 445]

> Protocol: 6





### How to verify Shadowing is enabled on the remote computer
1. Check if the following registry entries are present:

`[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\SessionData]`

`"AllowLockScreen"=dword:00000000`

`[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server]`

`"AllowRemoteRPC"=dword:00000001`

`[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services]`

`"Shadow"=dword:00000002`

> The allowed values for "Shadow" are:

> 0 – disable remote control;

> 1 — full control with user’s permission;

> 2 — full control without user’s permission;

> 3 — view session with user’s permission;

> 4 — view session without user’s permission.


2. Verify in the Task Scheduler the existence of the scheduled task “Disable Lock Screen”. It runs on user logon and after the session is unlocked and re-sets `"AllowLockScreen"=dword:00000000` (otherwise the value is changed to “1“ by the system).


3. Start **Windows Defender Firewall with Advanced Security console** - *wf.msc* (Run As Administrator) and in Monitoring -> Firewall, check the firewall rules "Remote Desktop - Shadow (TCP-In) - %SystemRoot%\system32\RdpSa.exe" and  "File and Printer Sharing (SMB-In) - 445/tcp" are enabled.


4. Ensure that Windows service *Remote Desktop Services* (TermService) on the remote machine is running. 



## Granting special permissions to use Shadowing
In its default settings, only members of Administrators group on the remote machine are able to connect using Shadowing.
In case you need to grant permissions to connect using Shadowing to other account, not a member of Administrators group, add special permissions to it.

**Important:** The example below does not work for granting permissions to Azure AD group, only Azure AD user. We have an opened ticket with Microsoft about this inconvenience. The article will be updated once solved.

* Retrieve the configuration of special permissions: 
`wmic /NameSpace:\\root\cimv2\TerminalServices PATH WIN32_TSPermissionsSetting.TerminalName="console" get StringSecurityDescriptor`

* Set special permissions to connect using Shadowing (an example for Azure AD account): 
`wmic /NameSpace:\\root\cimv2\TerminalServices PATH WIN32_TSPermissionsSetting.TerminalName="console" call AddAccount "AzureAD\adminUser@mydomain.com",2`
or if you prefer PowerShell (single line):
`get-ciminstance -namespace root\cimv2\terminalservices -class WIN32_TSPermissionsSetting | Where-Object TerminalName -EQ "console" | Invoke-CimMethod -MethodName AddAccount -Arguments @{AccountName="AzureAD\adminUser@mydomain.com";PermissionPreSet=2}`


* If you are wondering what is the value of "2" for in the command above, there are different values for AddAccount available, but only "2" grants sufficient permissions to both list sessions and connect using Shadowing:
[https://learn.microsoft.com/en-us/windows/win32/termserv/win32-tspermissionssetting-addaccount](https://learn.microsoft.com/en-us/windows/win32/termserv/win32-tspermissionssetting-addaccount)

* Reset values to the default: 
`wmic /namespace:\\root\CIMV2\TerminalServices PATH Win32_TSPermissionsSetting WHERE (TerminalName like 'console') CALL RestoreDefaults`

Always logoff the current session on the remote machine for the changes to take effect.






## Launching Shadowing session
If you can do without a fancy GUI application and are fine with text mode interface, after enabling Shadowing on the remote machine(s), follow these steps to initiate Shadowing connection from your computer:


1. Download [GitHub - Launching Shadowing session via Powershell](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/LaunchShadowSession%20%5Bpublic%5D.ps1) script.

2. Convert the script into an executable file: 

`Install-Module ps2exe`

`Invoke-ps2exe "LaunchShadowSession [public].ps1"`


3. Once you have your LaunchShadowSession.exe ready, start it with the credentials that are member of the local Administrators group on the remote machine. If your locally logged on user is a member of the remote machine Administrators group (or has granted [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing)), go ahead and start *LaunchShadowSession.exe*. 

> If not and you need to start LaunchShadowSession.exe under different credentials:
> - Hold Shift key and right click on the launchShadowSession.exe file. From the right-click context menu, select Run as different user. 
> - Enter the credentials of the account that is a member of local Administrators group on the remote machine (or has granted [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing)). If such account is in AzureAD, use the form AzureAD\userPrincipalName (e.g. AzureAD\adminUser@mydomain.com).
> - Enter the name / IP address of the remote machine. The shadowing session will be initiated. The console user will NOT be notified you have started to shadow him/her.

**Tip:** To disconnect from a user session and exit the Shadow mode, press ALT+* on your machine or Ctrl+* on the remote machine (if no alternative combinations are set).

**Important:** If nobody is logged on the console or the device is locked, the shadowing session cannot be established.


# Troubleshooting
## I see pause symbol in the shadowing window and I cannot interact with the session. What happened?
This shows up if you happen to initiate shadowing only seconds after the console user started to log in. If you suspect that is the case, wait for a minute or two and the remote screen will appear. 

More likely however, the screen saver kicked in or the lock screen locked the console session. You cannot continue unless someone stops the screen saver or unlocks the computer. You might forcibly log off the console session remotely, however someone physically at the console has to logs in to use shadowing again. 


**Recommendation:** Disable (or change) screen saver on the device. We had a case opened with Microsoft Support to solve the issue, however since screen savers are no longer supported, we had no luck. Officially, the screen saver *should not* block remote desktop shadowing, from experience though, it sometimes does. We tried a workaround by remotely terminating the screen saver process, this approach failed on AAD Joined devices due to the lack of WinRM support.

![image](https://user-images.githubusercontent.com/48955715/185445375-a327717a-3532-4765-acbd-d38d38d604b3.png)


## I am getting "Shadow Error: Unspecified error." message while connecting. How to fix it?
Check the value of *EnableHardwareMode* key in HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services\ on the remote machine. The issue often appears, if the value is 0 (disabled HW acceleration). Change the value to 1 (enable HW acceleration).

`[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services]`

`"EnableHardwareMode"=dword:00000001`

![image](https://user-images.githubusercontent.com/48955715/185445837-8c1ecec1-5763-46a0-89ad-771dd36c878d.png)


Or the console user session got stuck when logging off, the console session must be forcibly logged off. 
To forcibly log off the console session on the remote machine, start *cmd.exe* with the credentials of the account that is a member of local Administrators group on the remote machine:
> Run *quser console /server:remote_machine_name* command.

> Identify session ID associated with console session.

> Run *logoff sessionID /server:remote_machine_name*.


## "Shadow Error: The version of Windows running on this server does not support user shadowing."
If you are seeing such an error, even if 445/tcp is Open and we can query console session ID, first try to start Windows service *Remote Desktop Services* (TermService) on the remote machine. 

![image](https://user-images.githubusercontent.com/48955715/185923509-df707471-c867-4134-bf6f-1694b4da9c83.png)


## "Error 0x000006BA enumerating sessionnames, Error [1722]:The RPC server is unavailable."
Still working on this one, suspecting local firewall related issues. If you have an idea, please share in the comments.


## "Error 0x00000721 enumerating sessionnames, Error [1825]:A security package specific error occurred."
Use IP address of the device instead of the device name (Netbios or FQDN). The LaunchShadowSession script uses IP address and hopefully you never see such an error.



## Error message: 'No User exists for console'
The error might be displayed after calling *quser console /server:remote_machine_name* within LaunchShadowSession script.

It indicates either:
- no user is logged on at the console of the remote machine or,
- the user you run the LaunchShadowSession script under is not neither member of either Administrators, Remote Desktop Users group(s) on the remote machine nor has been granted [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing) to list sessions on the remote machine. 

Note: Membership in Remote Desktop Users group does not grant permissions to connect using Shadowing (only membership in Administrators group does and/or granting [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing) does). Membership in Remote Desktop Users group only allows to list the current session on the remote machine (and connect using regular Remote Desktop session).



## "Shadow Error: Access is denied."
The error indicates that the user you run the LaunchShadowSession script under is not member of Administrators group on the remote machine, nor has [special permissions](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-is-Microsoft's-free-alternative-to-VNC,-TeamViewer,-DameWare-etc.-(well,-sort-of-and-only-sometimes)#granting-special-permissions-to-use-shadowing) applied.

![image](https://user-images.githubusercontent.com/48955715/191732036-48c04356-e6d1-4017-99de-14ee647280da.png)



## After connecting, I can move the cursor or type, but the image is both distorted and frozen making Shadowing unusable. How to fix it?
The example of a skewed image: 

![image](https://user-images.githubusercontent.com/48955715/185965630-8b6a7113-66db-41d3-ae56-27de5aba8312.png)

Most of times the error message is displayed on the console of the remote machine:

![image](https://user-images.githubusercontent.com/48955715/185966964-b104b4ef-5954-45c2-8934-7b40f78a6d28.png)

And after you close shadowing session, you will not be able to initiate a new one, until you restart the remote machine. When trying you might get various error messages, such as:

![image](https://user-images.githubusercontent.com/48955715/186122158-24fc8672-dd64-41e5-b682-cf7438884f8c.png)

or 

![image](https://user-images.githubusercontent.com/48955715/185445837-8c1ecec1-5763-46a0-89ad-771dd36c878d.png)

**Unfortunately does not help in all cases:** If you encounter the issue, open _gpedit.msc_ on the remote machine, and navigate to Computer Configuration\ Administrative Templates\ Windows Components\ Remote Desktop Services\ Remote Desktop Session Host\ Remote Session Environment.

Ensure these policies are set as either **Not configured** or **Disabled**:
* Use hardware graphics adapters for all Remote Desktop Services sessions
* Configure H.264/AVC 444 hardware encoding for Remote Desktop Connections
* Prioritize H.264/AVC 444 graphics mode for Remote Desktop Connections

![image](https://user-images.githubusercontent.com/48955715/188625291-13930b5a-035c-4f1c-8648-0784199a9c43.png)


Thanks goes to Dragos Ioan Coste from Microsoft Support for the fix!


# All links mentioned in the article:
<https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx>

<http://microsoftplatform.blogspot.com/2013/07/detailed-walkthrough-on-remote-control.html>

<https://swarm.ptsecurity.com/remote-desktop-services-shadowing/>



Link to the second part: [Remote desktop shadowing troubleshooting](https://github.com/najki78/publicStuff/wiki/Remote-desktop-shadowing-troubleshooting)