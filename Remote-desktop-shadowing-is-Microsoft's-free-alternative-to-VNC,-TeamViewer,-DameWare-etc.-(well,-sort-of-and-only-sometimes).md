# Remote desktop shadowing
Remote desktop shadowing (also called shadow session mode) is built-in Windows feature (mirroring the remote computer “console” using RDP). 
Allows IT personnel to view and interact with the remote desktop while letting the screen visible to the onsite personnel.
Unlike _mstsc /console_, it does not lock the console view for locally logged on user. Allows both local console user and remote user to see the console screen simultaneously.

Microsoft is not pushing this feature much, luckily the Internet provides enough information for you to make it work.
The remaining part of this article focuses on setting up Shadowing using Intune and highly recommend you see [excellent Roman Maximov's Remote Desktop Shadowing summary](https://swarm.ptsecurity.com/remote-desktop-services-shadowing/) before reading further.



There are two main 
0 – No remote control allowed;
1 – Full Control with user’s permission;
2 – Full Control without user’s permission;
3 – View Session with user’s permission;
4 – View Session without user’s permission.







## Pros:
* free (built in Windows Client OS)
* built on Remote Desktop Services (even using same mstsc.exe client to connect)
* It can be configured not to require an approval of the console user to connect (therefore suitable for the machines with no permanent presence of the user)

And now some bad news. Shadowing is useful only in a few limited scenarios.

## Cons:
* Shadowing offers no indication that console is being shadowed (remotely watched) and therefore might only be used on non-sensitive machines where this does not cause a security concern (e.g. Windows 10 kiosk machines on the plant shop floor etc)
* Requires that *someone* is logged on to the console (when the console is logged off, you can still use Remote Desktop, if enabled)
* The console session cannot be locked (you have to ensure lock screen is disabled)
* Access is allowed only to members of local Administrators on the remote machine
* No additional functionality comparing to 3rd party products (no chat with console user, file transfer etc)
* The feature is unreliable at times (local firewall issue or providing distorted image when Shadowing)

# Enabling Shadowing on the remote computer
If you want to enable Shadowing using Intune, you can use these proactive remediations. Apart from enabling Shadowing, the script disables Lock screen functionality:
* [Proactive remediation - RemoteDesktopShadowing-Enable - Detection](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Detection%20%5Bpublic%5D.ps1)
* [Proactive remediation - RemoteDesktopShadowing-Enable - Remediation](https://github.com/najki78/publicStuff/blob/main/RemoteDesktopShadowing/Proactive%20remediation%20-%20RemoteDesktopShadowing-Enable%20-%20Remediation%20%5Bpublic%5D.ps1)

4 different options


# Launching Shadowing session.


# More information:
(https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx)
()