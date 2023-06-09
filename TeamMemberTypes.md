# Namespace: TeamMemberTypes

## Table of contents

### Interfaces

- [NewRole](../wiki/TeamMemberTypes.NewRole)
- [PermissionBase](../wiki/TeamMemberTypes.PermissionBase)
- [Profile](../wiki/TeamMemberTypes.Profile)
- [RolePrivileges](../wiki/TeamMemberTypes.RolePrivileges)
- [User](../wiki/TeamMemberTypes.User)

### Type Aliases

- [NewTeamMember](../wiki/TeamMemberTypes#newteammember)
- [Permission](../wiki/TeamMemberTypes#permission)
- [Role](../wiki/TeamMemberTypes#role)
- [TeamMember](../wiki/TeamMemberTypes#teammember)
- [TeamMemberBase](../wiki/TeamMemberTypes#teammemberbase)

## Type Aliases

### NewTeamMember

Ƭ **NewTeamMember**: [`TeamMemberBase`](../wiki/TeamMemberTypes#teammemberbase) & { `generatePassword`: `boolean`  }

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:34

___

### Permission

Ƭ **Permission**: [`PermissionBase`](../wiki/TeamMemberTypes.PermissionBase) & { `createdAt`: `string` ; `id`: `number` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:73

___

### Role

Ƭ **Role**: [`NewRole`](../wiki/TeamMemberTypes.NewRole) & { `id`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:55

___

### TeamMember

Ƭ **TeamMember**: [`TeamMemberBase`](../wiki/TeamMemberTypes#teammemberbase) & { `createdAt`: `string` ; `id`: `number` ; `isMfaEnabled?`: `boolean` ; `temporaryPasswordExpiry?`: `string` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:38

___

### TeamMemberBase

Ƭ **TeamMemberBase**: [`Profile`](../wiki/TeamMemberTypes.Profile) & { `formsAppEnvironmentIds?`: `number`[] ; `roleId`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/teamMembers.d.ts:29
