# Summary

Manage share permissions

# Default values

These values were collected from Windows Server 2019 in September 2022. These values may be different on other versions of Windows and may change in the future by Windows Update or in future versions of Windows.

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : BUILTIN\Administrators            (Allow) {FullControl}
         Server Operators                 (Allow) {FullControl}
         BUILTIN\Power Users              (Allow) {FullControl}
         BUILTIN\Guests                   (Deny)  {FullControl}
         NT AUTHORITY\ANONYMOUS LOGON     (Deny)  {FullControl}
         NT AUTHORITY\Authenticated Users (Allow) {FullControl}
```

# Rights

```yaml
FullControl            : 
ReadShareUserInfo      : 
ReadAdminShareUserInfo : 
SetShareInfo           : 
Delete                 : 
ReadControl            : 
WriteDAC               : 
WriteOwner             : 
```

# Example
