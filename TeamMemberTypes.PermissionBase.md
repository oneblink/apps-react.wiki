# Interface: PermissionBase

[TeamMemberTypes](../wiki/TeamMemberTypes).PermissionBase

## Table of contents

### Properties

- [formsAppEnvironmentIds](../wiki/TeamMemberTypes.PermissionBase#formsappenvironmentids)
- [isMfaEnabled](../wiki/TeamMemberTypes.PermissionBase#ismfaenabled)
- [isSuperUser](../wiki/TeamMemberTypes.PermissionBase#issuperuser)
- [links](../wiki/TeamMemberTypes.PermissionBase#links)
- [name](../wiki/TeamMemberTypes.PermissionBase#name)
- [privilege](../wiki/TeamMemberTypes.PermissionBase#privilege)
- [temporaryPasswordExpiry](../wiki/TeamMemberTypes.PermissionBase#temporarypasswordexpiry)

## Properties

### formsAppEnvironmentIds

• `Optional` **formsAppEnvironmentIds**: `number`[]

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:62

___

### isMfaEnabled

• `Optional` **isMfaEnabled**: `boolean`

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:64

___

### isSuperUser

• **isSuperUser**: `boolean`

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:70

___

### links

• **links**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `organisations` | `string` |
| `role` | [`Role`](../wiki/TeamMemberTypes#role) |
| `users` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:65

___

### name

• **name**: `string` \| [`NoU`](../wiki/MiscTypes#nou)

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:60

___

### privilege

• **privilege**: [`RolePrivileges`](../wiki/TeamMemberTypes.RolePrivileges)

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:61

___

### temporaryPasswordExpiry

• `Optional` **temporaryPasswordExpiry**: `string`

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:63
