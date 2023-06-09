# Namespace: MiscTypes

## Table of contents

### Interfaces

- [ABNValue](../wiki/MiscTypes.ABNValue)
- [QueryParameters](../wiki/MiscTypes.QueryParameters)
- [UserProfile](../wiki/MiscTypes.UserProfile)

### Type Aliases

- [ABNRecord](../wiki/MiscTypes#abnrecord)
- [BSBRecord](../wiki/MiscTypes#bsbrecord)
- [BaseSearchResult](../wiki/MiscTypes#basesearchresult)
- [GenericObject](../wiki/MiscTypes#genericobject)
- [IdResource](../wiki/MiscTypes#idresource)
- [NoU](../wiki/MiscTypes#nou)

## Type Aliases

### ABNRecord

Ƭ **ABNRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ABN` | [`ABNValue`](../wiki/MiscTypes.ABNValue) \| [`ABNValue`](../wiki/MiscTypes.ABNValue)[] |
| `ASICNumber` | `string` |
| `businessName` | ({ `effectiveFrom`: `string` ; `organisationName`: `string`  } \| ``null``)[] |
| `entityStatus` | { `effectiveFrom`: `string` ; `effectiveTo`: `string` ; `entityStatusCode`: `string`  } |
| `entityStatus.effectiveFrom` | `string` |
| `entityStatus.effectiveTo` | `string` |
| `entityStatus.entityStatusCode` | `string` |
| `entityType` | { `entityDescription`: `string` ; `entityTypeCode`: `string`  } |
| `entityType.entityDescription` | `string` |
| `entityType.entityTypeCode` | `string` |
| `goodsAndServicesTax?` | { `effectiveFrom`: `string` ; `effectiveTo`: `string`  } |
| `goodsAndServicesTax.effectiveFrom` | `string` |
| `goodsAndServicesTax.effectiveTo` | `string` |
| `legalName?` | { `familyName?`: `string` ; `givenName?`: `string` ; `otherGivenName?`: `string`  } |
| `legalName.familyName?` | `string` |
| `legalName.givenName?` | `string` |
| `legalName.otherGivenName?` | `string` |
| `mainBusinessPhysicalAddress?` | { `effectiveFrom`: `string` ; `effectiveTo`: `string` ; `postcode`: `string` ; `stateCode`: `string`  } |
| `mainBusinessPhysicalAddress.effectiveFrom` | `string` |
| `mainBusinessPhysicalAddress.effectiveTo` | `string` |
| `mainBusinessPhysicalAddress.postcode` | `string` |
| `mainBusinessPhysicalAddress.stateCode` | `string` |
| `mainName?` | { `effectiveFrom`: `string` ; `organisationName`: `string`  } |
| `mainName.effectiveFrom` | `string` |
| `mainName.organisationName` | `string` |
| `mainTradingName?` | { `effectiveFrom`: `string` ; `organisationName`: `string`  } |
| `mainTradingName.effectiveFrom` | `string` |
| `mainTradingName.organisationName` | `string` |
| `otherTradingName?` | { `effectiveFrom`: `string` ; `organisationName`: `string`  } |
| `otherTradingName.effectiveFrom` | `string` |
| `otherTradingName.organisationName` | `string` |
| `recordLastUpdatedDate` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:62

___

### BSBRecord

Ƭ **BSBRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `bsb` | `string` |
| `financialInstitutionMnemonic` | `string` |
| `name` | `string` |
| `paymentsFlags?` | `string` |
| `postcode` | `string` |
| `state` | `string` |
| `street` | `string` |
| `suburb` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:108

___

### BaseSearchResult

Ƭ **BaseSearchResult**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `meta` | { `limit?`: `number` ; `nextOffset?`: `number` ; `offset?`: `number`  } |
| `meta.limit?` | `number` |
| `meta.nextOffset?` | `number` |
| `meta.offset?` | `number` |

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:48

___

### GenericObject

Ƭ **GenericObject**: `Record`<`string`, `unknown`\>

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:46

___

### IdResource

Ƭ **IdResource**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createdAt` | `string` |
| `id` | `number` |
| `updatedAt` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:119

___

### NoU

Ƭ **NoU**: ``null`` \| `undefined`

#### Defined in

node_modules/@oneblink/types/typescript/misc.d.ts:1
