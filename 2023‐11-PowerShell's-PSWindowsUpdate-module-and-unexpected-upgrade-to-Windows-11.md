Several of our Windows 10 machines that we are updating using great PowerShell's [PSWindowsUpdate](https://www.powershellgallery.com/packages/PSWindowsUpdate) module by [Michal Gajda](https://github.com/mgajda83/PSWindowsUpdate) (using `Install-WindowsUpdate -AcceptAll -IgnoreReboot`) unexpectedly upgraded to Windows 11. Despite that in Intune, in 'Update rings for Windows 10 and later', these devices have 'Upgrade Windows 10 devices to Latest Windows 11 release:' configured as 'No'. 

While chatting with Michal, he recommended to set maximum [Target version for Feature updates](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update#targetreleaseversion), since his module is using built-in Windows Update API and uses Windows Update settings on the machine.

I have tested, Intune's 'Feature updates for Windows 10 and later' but I have not found it reliable in stopping upgrade to Win 11.

What worked reliably though and prevented unexpected upgrades to Windows 11 was the old-fashioned registry change: 

`reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v TargetReleaseVersion /t REG_DWORD /d 1`

`reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v TargetReleaseVersionInfo /t REG_SZ /d 22H2`

`reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v ProductVersion /t REG_SZ /d "Windows 10"`