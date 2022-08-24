Retrieves one or more SMB security descriptor(s) from the registry and converts them into an SMBSecurityDescriptor object.

The SMBSecurityDescriptor object can be modified to alter the SMB server (LanmanServer) security settings. The SMBSecurityDescriptor can be saved to the system once alterations are done.

| :memo: NOTE                |
|:---------------------------|
| The Save-SMBSecurity cmdlet will only accept an SMBSecurityDescriptor object created by Get-SMBSecurity. |

# Syntax

# Examples

# Parameters

### -SecurityDescriptorName

The name of the SMB SecurityDescriptor to be retrieved. All SMB SecurityDescriptors are returned when this parameter is not present.

| Item  | Value  |
|---|---|
| Type:  | System.String[] |
| Parameter Sets:  | None  |
|  Aliases: | SDName, Name  |
|   |   |
| Required:  | False  |
| Position:  | Named  |
| Default value:  | None  |
| Accept pipeline input:  | False  |
| Accept wildcard characters:  | False  |


