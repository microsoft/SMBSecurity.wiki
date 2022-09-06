# Summary

Modifies the default permissions used when a new share is created.

# Default values

```yaml
Owner : NT AUTHORITY\SYSTEM
Group : NT AUTHORITY\SYSTEM
ACLs  : Everyone (Allow) {FullControl}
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

