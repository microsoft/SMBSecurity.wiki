# Summary

Manage Printer Shares

# Default values

These values were collected from Windows Server 2019 in September 2022. These values may be different on other versions of Windows and may change in the future by Windows Update or in future versions of Windows.

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : BUILTIN\Administrators       (Allow) {FullControl}
        Server Operators             (Allow) {FullControl}
        BUILTIN\Print Operators      (Allow) {FullControl}
        BUILTIN\Power Users          (Allow) {FullControl}
        Everyone                     (Allow) {ReadShareInfo}
        NT AUTHORITY\ANONYMOUS LOGON (Allow) {ReadShareInfo}
        NT AUTHORITY\NETWORK SERVICE (Allow) {ReadAdministrativeShareInfo}
        NT AUTHORITY\INTERACTIVE     (Allow) {ReadAdministrativeShareInfo}
        NT AUTHORITY\SERVICE         (Allow) {ReadAdministrativeShareInfo}
        NT AUTHORITY\BATCH           (Allow) {ReadAdministrativeShareInfo}
```

# Rights

```yaml
FullControl                 : 
ReadShareInfo               : 
ReadAdministrativeShareInfo : 
ChangeShareInfo             : 
Delete                      : 
ReadControl                 : 
WriteDAC                    : 
WriteOwner                  : 
```

# Example
