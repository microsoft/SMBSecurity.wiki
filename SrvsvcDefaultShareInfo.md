# Summary

Modifies the default permissions used when a new share is created.

# Default values

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : Everyone (Allow) {Read}
```

| ❗Special Note ❗ |
|--------------------|
| The SrvsvcDefaultShareInfo SMB security descriptor (SD) does not appear in the registry by default. This is the expected behavior. The SMB SD will only appear when modified. |

# Rights

```yaml
FullControl : All permissions are granted.
Change      : Read, write, and delete access.
Read        : Read-only access.
```

# Example

This example is from Windows Server 2019. The ACL defaults may vary by version of Windows.

- Open an elevated PowerShell terminal (Run as Administrator). Both Windows PowerShell 5.1 and PowerShell 7+ are supported.
- Create a new share.

```PowerShell
New-SmbShare -Name "Test" -Path "C:\Test"
```

- Check the share permissions.

```powershell
(Get-SmbShare Test).PresetPathAcl.Access
```

Output:
```
FileSystemRights  : ReadAndExecute, Synchronize
AccessControlType : Allow
IdentityReference : Everyone
IsInherited       : False
InheritanceFlags  : ContainerInherit, ObjectInherit
PropagationFlags  : None
```

- Run these commands to create the SMBSecurityDescriptor object for SrvsvcDefaultShareInfo.

```PowerShell
$sdName = "SrvsvcDefaultShareInfo"
$SD = Get-SMBSecurity $sdName
$SD
```

Output:
```
DisplayName : SMB SecurityDescriptor Object
Name        : SrvsvcDefaultShareInfo
Description : Default Share Permissions
Owner       : NT AUTHORITY\SYSTEM
Group       : NT AUTHORITY\SYSTEM
DACL        : {Everyone (Allow) {Read}}
```

