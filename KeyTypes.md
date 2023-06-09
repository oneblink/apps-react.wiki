# Namespace: KeyTypes

## Table of contents

### Interfaces

- [Key](../wiki/KeyTypes.Key)

### Type Aliases

- [DeveloperKeyAccess](../wiki/KeyTypes#developerkeyaccess)
- [DeveloperKeyJWTPayload](../wiki/KeyTypes#developerkeyjwtpayload)

## Type Aliases

### DeveloperKeyAccess

Ƭ **DeveloperKeyAccess**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `forms?` | { `read`: { `ids`: `number`[]  }  } |
| `forms.read` | { `ids`: `number`[]  } |
| `forms.read.ids` | `number`[] |
| `prefillData?` | { `read`: { `ids`: `string`[]  }  } |
| `prefillData.read` | { `ids`: `string`[]  } |
| `prefillData.read.ids` | `string`[] |
| `submissions?` | { `create`: { `formIds`: `number`[]  }  } |
| `submissions.create` | { `formIds`: `number`[]  } |
| `submissions.create.formIds` | `number`[] |

#### Defined in

node_modules/@oneblink/types/typescript/keys.d.ts:17

___

### DeveloperKeyJWTPayload

Ƭ **DeveloperKeyJWTPayload**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `oneblink:access?` | [`DeveloperKeyAccess`](../wiki/KeyTypes#developerkeyaccess) |

#### Defined in

node_modules/@oneblink/types/typescript/keys.d.ts:35
