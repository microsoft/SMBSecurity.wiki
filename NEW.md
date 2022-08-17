These [cmdlets](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview) will create SMB security objects that can be used to modify existing SMB security.

| :memo: NOTE                |
|:---------------------------|
| The -ComputerName parameter is currently not supported! Please use [PSRemoting](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote) to manage servers remotely.     |

- [New-SMBSecDescriptor](https://github.com/microsoft/SMBSecurity/wiki/New%E2%80%90SMBSecDescriptor)
- [New-SMBSecOwner](https://github.com/microsoft/SMBSecurity/wiki/New%E2%80%90SMBSecOwner)
- [New-SMBSecGroup](https://github.com/microsoft/SMBSecurity/wiki/New%E2%80%90SMBSecGroup)
- [New-SMBSecDACL](https://github.com/microsoft/SMBSecurity/wiki/New%E2%80%90SMBSecDACL)