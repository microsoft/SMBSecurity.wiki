# Summary

Connect to Administrative Shares

# Default values

These values were collected from Windows Server 2019 in September 2022. These values may be different on other versions of Windows and may change in the future by Windows Update or in future versions of Windows.

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : BUILTIN\Administrators   (Allow) {FullControl}
        Server Operators         (Allow) {FullControl}
        BUILTIN\Backup Operators (Allow) {FullControl}
        NT AUTHORITY\INTERACTIVE (Allow) {FullControl}
        NT AUTHORITY\SERVICE     (Allow) {FullControl}
        NT AUTHORITY\BATCH       (Allow) {FullControl}
```

# Rights

```yaml
FullControl           : 
ConnectToServer       : 
ConnectToPausedServer : 
Delete                : 
ReadControl           : 
WriteDAC              : 
WriteOwner            : 
```

# Example
