A remediation example script has been added under the Remediation directory of the repo to demonstrates how to remove Authenticated Users from SrvsvcSessionInfo on a Windows Server 2016 domain controller (DC). This is a common remediation 

[Remove-SessionInfoAuthenticatedUsers.ps1](https://github.com/microsoft/SMBSecurity/blob/main/Remediation/Remove-SessionInfoAuthenticatedUsers.ps1) will need to be unblocked (Unblock-File) if SMBSecurity was downloaded as a ZIP archive. This should not be an issue if the repo was cloned using git.

Sample execution:
```powershell
CD C:\Scripts\SMBSecurity
.\Remediation\Remove-SessionInfoAuthenticatedUsers.ps1
```

Sample output:
```powershell
Authenticated Users was removed from the SrvsvcSessionInfo security descriptor. The current rights are:

SecurityDescriptor Account                Access Right
------------------ -------                ------ -----
 SrvsvcSessionInfo BUILTIN\Administrators  Allow {FullControl}
 SrvsvcSessionInfo Server Operators        Allow {FullControl}
 SrvsvcSessionInfo BUILTIN\Power Users     Allow {FullControl}



The operation completed successfully.


The backup file is located at: C:\Users\Administrator\AppData\Local\SMBSecurity\Backup-SrvsvcSessionInfo-SMBSec-20032025-1204563915.xml

The updated DefaultSecurity key has been exported to: C:\Scripts\SMBSecurity\Remediation\SMBSecurityDescriptors.reg

The binary string for the updated SrvsvcSessionInfo registry value is:

01041281000<snip>
```