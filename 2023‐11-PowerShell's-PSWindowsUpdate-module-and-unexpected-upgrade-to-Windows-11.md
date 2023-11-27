Several of our Windows 10 machines that we are updating using great PowerShell's [PSWindowsUpdate](https://www.powershellgallery.com/packages/PSWindowsUpdate) module by Michal Gajda (using `Install-WindowsUpdate -AcceptAll -IgnoreReboot`) unexpectedly upgraded to Windows 11. Despite that in Intune, in 'Update rings for Windows 10 and later', these devices have 'Upgrade Windows 10 devices to Latest Windows 11 release:' configured as 'No'. 

You may try to set maximum Target Version for Feature Updates.
https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update#targetreleaseversion


Sorry, module don’t support it. In module I using builtin Windows Update API and this can’t allow that. It is basing on Windows Update setting on machine.




Good news is that I have contacted the developer of the Powershell module we use to auto-update Shopfloor PCs and with his help, changed the update script to force Windows to stay on Windows 10 22H2. 
This week, with Jens' help (Danke sehr!), we have performed successful testing both in my lab and on some of your Shopfloor machines.
If there will be no objection, on Monday, I would like to re-enable the auto-update for a group of devices updating on Wednesday at 7AM (mostly Hannover). 


eek's testing, Intune's Devices | Feature updates for Windows 10 and later feature is not reliable in stopping upgrade to Win 11.

Therefore, for now for testing in Hannover (Intune-Patch-SF-AutoRestart-Day3-EVRWed7AM), I am applying Remediation 'Force Feature Update - Windows 10 22H2' that works nicely in preventing that:


reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v TargetReleaseVersion /t REG_DWORD /d 1

reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v TargetReleaseVersionInfo /t REG_SZ /d 22H2

reg add HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /f /v ProductVersion /t REG_SZ /d "Windows 10"