# Remote desktop shadowing
Remote desktop shadowing (also called shadow session mode) is one of the lesser known [Windows features](https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx) that enables mirroring of the remote computer “console” using RDP. 

It allows IT personnel to view (and interact with) the remote desktop while letting the screen visible to the personnel behind the console.
Unlike _mstsc /console_, it does not lock the console view for locally logged on user, letting both local console user and remote user to see the console screen simultaneously.


The remaining part of this article focuses on setting up Shadowing using Intune and highly recommend you see [excellent Roman Maximov's Remote Desktop Shadowing summary](https://swarm.ptsecurity.com/remote-desktop-services-shadowing/) before reading further.


When enabled, there are two main modes in which Shadowing might operate:
* *Attended* - asking remote computer's console logged on user permission to establish Shadowing
* *Unattended* - not asking for any approval (potentially dangerous from the security perspective, but very useful for the machines with no permanent presence of the user)
Each of these modes might be configured for Full Control or View Session only. 


## Pros:
* free (built in Windows Client OS)
* built on Remote Desktop Services (even using *mstsc.exe* client to connect)

## Cons:
* Important: In unattended mode, Shadowing offers no indication that console is being shadowed (remotely watched) and therefore might only be used on non-sensitive machines where this does not cause a security concern (e.g. Windows 10 kiosk machines on the plant shop floor etc)
* Requires that *someone* is logged on to the console (when the console is logged off, you can still use Remote Desktop, if enabled)
* The console session cannot be locked (you have to ensure lock screen is disabled - scripts below handle that)
* Access is allowed only to members of local Administrators on the remote machine (there is a workaround using WMIC documented [here](http://microsoftplatform.blogspot.com/2013/07/detailed-walkthrough-on-remote-control.html), however I have not tested it myself, please leave a comment if you have)
* No additional functionality comparing to 3rd party products (no chat with console user, file transfer etc)
* The feature is unreliable at times (local firewall issue or providing distorted image when Shadowing)


# Enabling Shadowing on the remote computer
If you want to enable Shadowing using Intune, you can use these proactive remediations. Apart from enabling Shadowing, the script disables Lock screen functionality:
* [Proactive remediation - RemoteDesktopShadowing-Enable - Detection](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Detection%20%5Bpublic%5D.ps1)
* [Proactive remediation - RemoteDesktopShadowing-Enable - Remediation](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Remediation%20%5Bpublic%5D.ps1)


# Launching Shadowing session
[Launching Shadowing session via Powershell](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/LaunchShadowSession%20%5Bpublic%5D.ps1)

# All links mentioned in the article:
<https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx>

<http://microsoftplatform.blogspot.com/2013/07/detailed-walkthrough-on-remote-control.html>

<https://swarm.ptsecurity.com/remote-desktop-services-shadowing/>