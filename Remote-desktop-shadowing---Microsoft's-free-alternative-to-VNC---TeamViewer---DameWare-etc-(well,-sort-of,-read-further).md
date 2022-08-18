*Remote desktop shadowing* (also called shadow session mode) is built-in Windows feature (basically RDP access to the computer “console”) and allows IT personnel to view and interact with the remote desktop while letting the screen visible to the onsite personnel.

very specific scenarios

(https://social.technet.microsoft.com/wiki/contents/articles/19804.remote-desktop-services-session-shadowing.aspx)

Pros:
- free
- built on Remote Desktop Services (even using same mstsc.exe client to connect)

Cons:
- no additional functionality
- access is allowed only to members of local Administrators on the remote machine
dangerous, no indication you are being shadowed
sometimes unreliable, firewall, distorted image
