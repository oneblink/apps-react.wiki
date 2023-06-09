# Interface: UserProfile

[MiscTypes](../wiki/MiscTypes).UserProfile

## Table of contents

### Properties

- [email](../wiki/MiscTypes.UserProfile#email)
- [emailVerified](../wiki/MiscTypes.UserProfile#emailverified)
- [firstName](../wiki/MiscTypes.UserProfile#firstname)
- [fullName](../wiki/MiscTypes.UserProfile#fullname)
- [isSAMLUser](../wiki/MiscTypes.UserProfile#issamluser)
- [lastName](../wiki/MiscTypes.UserProfile#lastname)
- [phoneNumber](../wiki/MiscTypes.UserProfile#phonenumber)
- [phoneNumberVerified](../wiki/MiscTypes.UserProfile#phonenumberverified)
- [picture](../wiki/MiscTypes.UserProfile#picture)
- [providerType](../wiki/MiscTypes.UserProfile#providertype)
- [providerUserId](../wiki/MiscTypes.UserProfile#provideruserid)
- [role](../wiki/MiscTypes.UserProfile#role)
- [supervisor](../wiki/MiscTypes.UserProfile#supervisor)
- [userId](../wiki/MiscTypes.UserProfile#userid)
- [username](../wiki/MiscTypes.UserProfile#username)

## Properties

### email

• `Optional` **email**: `string`

The user's email address

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:15

___

### emailVerified

• `Optional` **emailVerified**: `boolean`

True if the email address is verified

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:17

___

### firstName

• `Optional` **firstName**: `string`

The user's first name

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:19

___

### fullName

• `Optional` **fullName**: `string`

The user's full name

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:23

___

### isSAMLUser

• `Optional` **isSAMLUser**: `boolean`

`true` if the user logged in using a SAML provider

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:5

___

### lastName

• `Optional` **lastName**: `string`

The user's last name

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:21

___

### phoneNumber

• `Optional` **phoneNumber**: `string`

The user's phone number from a SAML configuration

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:38

___

### phoneNumberVerified

• `Optional` **phoneNumberVerified**: `boolean`

True if the phone number is verified

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:40

___

### picture

• `Optional` **picture**: `string`

A URL to a picture of the user

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:25

___

### providerType

• `Optional` **providerType**: `string`

Which provider was used to login

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:7

___

### providerUserId

• `Optional` **providerUserId**: `string`

The id of the user from the login provider

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:9

___

### role

• `Optional` **role**: `string`

The user's role from a SAML configuration

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:27

___

### supervisor

• `Optional` **supervisor**: `Object`

The user's supervisor information from a SAML configuration

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `email?` | `string` | The user's supervisor's full email address |
| `fullName?` | `string` | The user's supervisor's full name |
| `providerUserId?` | `string` | The user's supervisor's user id from the login provider |

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:29

___

### userId

• **userId**: `string`

The id of the user from OneBlink

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:11

___

### username

• **username**: `string`

The username used to login

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:13
