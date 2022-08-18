# Remote desktop shadowing
Remote desktop shadowing (also called shadow session mode) is one of the lesser known [Windows features](https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx) that enables connecting to the remote computer “console” using RDP. 

It allows IT personnel to view (and interact with) the remote desktop while letting the screen visible to the personnel behind the console.
Unlike _mstsc /console_, it does not lock the console view for locally logged on user, letting both local console user and remote user to see the console screen simultaneously.


The remaining part of this article focuses on setting up Shadowing using Intune and highly recommend you see [excellent Roman Maximov's Remote Desktop Shadowing summary](https://swarm.ptsecurity.com/remote-desktop-services-shadowing/) before reading further.


When enabled, there are two main modes in which Shadowing might operate:
* *Attended* - asking remote computer's console logged on user permission to establish Shadowing
* *Unattended* - not asking for any approval (potentially dangerous from the security perspective, but very useful for the machines with no permanent presence of the user)
Each of these modes might be configured for Full Control or View Session only. 


## Pros:
* Free (built in Windows Client OS)
* Built on Remote Desktop Services (even using *mstsc.exe* client to connect)
* Works fine with Windows 10 clients, both AAD joined and Hybrid joined (assuming AD only clients as well, but not having such client for testing)

## Cons:
* Important: In unattended mode, Shadowing offers no indication that console is being shadowed (remotely watched) and therefore might only be used on non-sensitive machines where this does not cause a security concern (e.g. Windows 10 kiosk machines on the plant shop floor etc)
* Requires that *someone* is logged on to the console (the console is logged off, you can still use traditional *mstsc /console* Remote Desktop, if enabled)
* The console session cannot be locked (you have to ensure lock screen is disabled - proactive remediation script below handles that)
* Access is allowed only to members of local Administrators on the remote machine (there is a workaround using WMIC documented [here](http://microsoftplatform.blogspot.com/2013/07/detailed-walkthrough-on-remote-control.html), however I have not tested it myself, please leave a comment if you have)
* No additional functionality comparing to 3rd party products (no chat with console user, file transfer etc)
* The feature is unreliable at times (local firewall issue or providing distorted image when Shadowing)


# Enabling Shadowing on the remote computer
The scripts below configure Shadowing for the *Full control without user approval* scenario (unattended mode).


> For Attended mode (with user approval), there are few modifications needed to the scripts:
> - changing the `Shadow` registry value from "2" (*Full control without user approval*) to either "1" (*Full control with user’s permission*) or "3" (*View session with user’s permission*),
> - removing `AllowLockScreen` registry key that is disabling Lock screen and
> - removing creation of the scheduled task "Disable Lock Screen" (that ensures the screen is never locked).



## Enabling required services on the Windows client
If you want to enable Shadowing using Intune, you can use these proactive remediations. Apart from enabling Shadowing, the script disables Lock screen functionality. The scripts run in SYSTEM context (Run this script using the logged-on credentials: No). The device has to be restarted after first run of the script to take the changes into effect.
* [GitHub - Proactive remediation - RemoteDesktopShadowing-Enable - Detection](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Detection%20%5Bpublic%5D.ps1)
* [GitHub - Proactive remediation - RemoteDesktopShadowing-Enable - Remediation](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Remediation%20%5Bpublic%5D.ps1)


## Enabling local Windows firewall exceptions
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





### How to verify Shadowing is enabled on the target computer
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




# Launching Shadowing session
The script below provides instruction how to convert it into EXE file. 

Once you have your LaunchShadowSession.exe ready, 

2.	Hold Shift key and right click on the launchShadowSession.exe file. From the right-click context menu, select Run as different user. 
•	The Field Engineer’s SA account that is a member of local Administrators group on the kiosk PC 

3.	Enter your SA credentials in the AzureAD\serverAccessAccount@clarios.com (or AzureAD\serverAccessAccount@oneclarios.com) form, depending on your account.

Note: This step replaces remembering VNC password and ensures only local Admins on the target machine are able to shadow the target machine.

4.	Enter the name / IP address of the kiosk PC configured earlier. The shadowing session will be initiated. The kiosk user will NOT be notified you have started to shadow him/her.

Tip. To disconnect from a user session and exit the Shadow mode, press ALT+* on the Field Engineer’s workstation or Ctrl+* on the target PC (if no alternative combinations are set).

o	Important: If nobody is logged on the kiosk PC (on the console), the shadowing session cannot be established.



[GitHub - Launching Shadowing session via Powershell](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/LaunchShadowSession%20%5Bpublic%5D.ps1)

# All links mentioned in the article:
<https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx>

<http://microsoftplatform.blogspot.com/2013/07/detailed-walkthrough-on-remote-control.html>

<https://swarm.ptsecurity.com/remote-desktop-services-shadowing/>