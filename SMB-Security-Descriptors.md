A [security descriptor](https://docs.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) (SD) is used to define permissions for an object or service within Windows. SMB uses SDs to control access to the file and print server settings within Windows.

There are currently fourteen (14) SDs in Windows, as of Windows Server 2022 and Windows 11 22H2. These are:

- [SrvsvcConfigInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcConfigInfo) 
- [SrvsvcConnection](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcConnection)
- [SrvsvcFile](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcFile)
- [SrvsvcServerDiskEnum](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcServerDiskEnum)
- [SrvsvcSessionInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcSessionInfo)
- [SrvsvcShareAdminConnect](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcShareAdminConnect)
- [SrvsvcShareAdminInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcShareAdminInfo)
- [SrvsvcShareChange](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcShareChange)
- [SrvsvcShareConnect](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcShareConnect)
- [SrvsvcShareFileInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcShareFileInfo)
- [SrvsvcSharePrintInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcSharePrintInfo)
- [SrvsvcStatisticsInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcStatisticsInfo)
- [SrvsvcTransportEnum](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcTransportEnum)
- [SrvsvcDefaultShareInfo](https://github.com/microsoft/SMBSecurity/wiki/SrvsvcDefaultShareInfo)

Click on an SD to go to the description of the SD and how it affects SMB in Windows.