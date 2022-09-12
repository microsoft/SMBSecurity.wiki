# Summary

Manage File/Print Server Sessions

# Default values

These values were collected from Windows Server 2019 in September 2022. These values may be different on other versions of Windows and may change in the future by Windows Update or in future versions of Windows.

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : BUILTIN\Administrators   (Allow) {FullControl}
        Server Operators         (Allow) {FullControl}
        BUILTIN\Power Users      (Allow) {FullControl}
        NT AUTHORITY\INTERACTIVE (Allow) {ReadSessionInfo}
        NT AUTHORITY\SERVICE     (Allow) {ReadSessionInfo}
        NT AUTHORITY\BATCH       (Allow) {ReadSessionInfo}
```

# Rights

```yaml
FullControl                   : 
ReadSessionInfo               : 
ReadAdministrativeSessionInfo : 
ChangeServerInfo              : 
Delete                        : 
ReadControl                   : 
WriteDAC                      : 
WriteOwner                    : 
```

# Example
