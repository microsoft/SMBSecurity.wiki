## Welcome to the SMBSecurity wiki!

### About

The SMBSecurity module modifies the [Security Descriptors](https://docs.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) (SD) for Windows SMB Server. The SDs for SMB Server, known as LanmanServer or the Server service, control access to the file and print shares in Windows. Operations such as, which accounts can access the admin shares (C$, D$, etc.), view share details, modify shares, and so on.

This wiki covers SMBSecurity usage and terminology for the module.

### Requirements

The SMBSecurity module requires Windows PowerShell 5.1 or PowerShell 7.2. 

The module is tested on Windows Server 2016 and newer, and Windows 10/11. The module may work with Windows Server 2012 [R2], but it is currently untested and unsupported due to being near [end of life](https://docs.microsoft.com/en-us/lifecycle/products/windows-server-2012-r2).