# Namespace: IntegrationTypes

## Table of contents

### Type Aliases

- [DeleteIntegrationValidationResults](../wiki/IntegrationTypes#deleteintegrationvalidationresults)
- [Integration](../wiki/IntegrationTypes#integration)
- [IntegrationBPOINT](../wiki/IntegrationTypes#integrationbpoint)
- [IntegrationBPOINTEnvironment](../wiki/IntegrationTypes#integrationbpointenvironment)
- [IntegrationBase](../wiki/IntegrationTypes#integrationbase)
- [IntegrationCPHCMS](../wiki/IntegrationTypes#integrationcphcms)
- [IntegrationCPPay](../wiki/IntegrationTypes#integrationcppay)
- [IntegrationCPPayGateway](../wiki/IntegrationTypes#integrationcppaygateway)
- [IntegrationCivica](../wiki/IntegrationTypes#integrationcivica)
- [IntegrationCivicaEnvironment](../wiki/IntegrationTypes#integrationcivicaenvironment)
- [IntegrationFreshdesk](../wiki/IntegrationTypes#integrationfreshdesk)
- [IntegrationGeoscape](../wiki/IntegrationTypes#integrationgeoscape)
- [IntegrationMailGun](../wiki/IntegrationTypes#integrationmailgun)
- [IntegrationPoint](../wiki/IntegrationTypes#integrationpoint)
- [IntegrationRecaptcha](../wiki/IntegrationTypes#integrationrecaptcha)
- [IntegrationRecaptchaDomain](../wiki/IntegrationTypes#integrationrecaptchadomain)
- [IntegrationScheduling](../wiki/IntegrationTypes#integrationscheduling)
- [IntegrationSchedulingProvider](../wiki/IntegrationTypes#integrationschedulingprovider)
- [IntegrationTrim](../wiki/IntegrationTypes#integrationtrim)
- [IntegrationTrimEnvironment](../wiki/IntegrationTypes#integrationtrimenvironment)
- [IntegrationType](../wiki/IntegrationTypes#integrationtype)
- [IntegrationWestpacQuickWeb](../wiki/IntegrationTypes#integrationwestpacquickweb)
- [IntegrationWestpacQuickWebEnvironment](../wiki/IntegrationTypes#integrationwestpacquickwebenvironment)

## Type Aliases

### DeleteIntegrationValidationResults

Ƭ **DeleteIntegrationValidationResults**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `forms` | { `formId`: `number` ; `formName`: `string`  }[] |
| `formsApps` | { `formsAppId`: `number` ; `formsAppName`: `string`  }[] |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:181

___

### Integration

Ƭ **Integration**: [`IntegrationTrim`](../wiki/IntegrationTypes#integrationtrim) \| [`IntegrationCPPay`](../wiki/IntegrationTypes#integrationcppay) \| [`IntegrationCPHCMS`](../wiki/IntegrationTypes#integrationcphcms) \| [`IntegrationBPOINT`](../wiki/IntegrationTypes#integrationbpoint) \| [`IntegrationGeoscape`](../wiki/IntegrationTypes#integrationgeoscape) \| [`IntegrationPoint`](../wiki/IntegrationTypes#integrationpoint) \| [`IntegrationRecaptcha`](../wiki/IntegrationTypes#integrationrecaptcha) \| [`IntegrationWestpacQuickWeb`](../wiki/IntegrationTypes#integrationwestpacquickweb) \| [`IntegrationCivica`](../wiki/IntegrationTypes#integrationcivica) \| [`IntegrationScheduling`](../wiki/IntegrationTypes#integrationscheduling) \| [`IntegrationFreshdesk`](../wiki/IntegrationTypes#integrationfreshdesk) \| [`IntegrationMailGun`](../wiki/IntegrationTypes#integrationmailgun)

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:186

___

### IntegrationBPOINT

Ƭ **IntegrationBPOINT**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `environments`: [`IntegrationBPOINTEnvironment`](../wiki/IntegrationTypes#integrationbpointenvironment)[]  } ; `type`: ``"BPOINT"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:98

___

### IntegrationBPOINTEnvironment

Ƭ **IntegrationBPOINTEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `baseUrl` | `string` |
| `billerCode?` | `string` |
| `id` | `string` |
| `isTestMode?` | `boolean` |
| `label` | `string` |
| `merchantNumber` | `string` |
| `password` | `string` |
| `shortMerchantName` | `string` |
| `username` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:87

___

### IntegrationBase

Ƭ **IntegrationBase**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createdAt` | `Date` |
| `organisationId` | `string` |
| `updatedAt` | `Date` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:15

___

### IntegrationCPHCMS

Ƭ **IntegrationCPHCMS**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `baseUrl`: `string` ; `clientId`: `string` ; `clientSecret`: `string`  } ; `type`: ``"CP_HCMS"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:65

___

### IntegrationCPPay

Ƭ **IntegrationCPPay**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `baseUrl`: `string` ; `gateways`: [`IntegrationCPPayGateway`](../wiki/IntegrationTypes#integrationcppaygateway)[]  } ; `type`: ``"CP_PAY"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:57

___

### IntegrationCPPayGateway

Ƭ **IntegrationCPPayGateway**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `clientId` | `string` |
| `clientSecret` | `string` |
| `id` | `string` |
| `label` | `string` |
| `paymentType?` | `number` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:49

___

### IntegrationCivica

Ƭ **IntegrationCivica**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `environments`: [`IntegrationCivicaEnvironment`](../wiki/IntegrationTypes#integrationcivicaenvironment)[]  } ; `type`: ``"CIVICA"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:42

___

### IntegrationCivicaEnvironment

Ƭ **IntegrationCivicaEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `baseUrl` | `string` |
| `id` | `string` |
| `label` | `string` |
| `password` | `string` |
| `username` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:35

___

### IntegrationFreshdesk

Ƭ **IntegrationFreshdesk**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `apiKey`: `string` ; `baseUrl`: `string`  } ; `type`: ``"FRESHDESK"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:147

___

### IntegrationGeoscape

Ƭ **IntegrationGeoscape**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `apiKey`: `string`  } ; `type`: ``"GEOSCAPE"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:121

___

### IntegrationMailGun

Ƭ **IntegrationMailGun**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `apiKey`: `string` ; `domain`: `string` ; `userVariables?`: { `key`: `string`  } & { `text`: `string` ; `type`: ``"TEXT"``  } \| { `type`: ``"ENVIRONMENT_NAME"`` \| ``"FORM_DESCRIPTION"`` \| ``"FORM_ID"`` \| ``"SUBMISSION_ID"`` \| ``"EXTERNAL_ID"``  }[]  } ; `type`: ``"MAILGUN"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:155

___

### IntegrationPoint

Ƭ **IntegrationPoint**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `apiKey`: `string`  } ; `type`: ``"POINT"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:128

___

### IntegrationRecaptcha

Ƭ **IntegrationRecaptcha**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `domains`: [`IntegrationRecaptchaDomain`](../wiki/IntegrationTypes#integrationrecaptchadomain)[]  } ; `type`: ``"RECAPTCHA"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:74

___

### IntegrationRecaptchaDomain

Ƭ **IntegrationRecaptchaDomain**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `label` | `string` |
| `privateKey` | `string` |
| `publicKey` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:81

___

### IntegrationScheduling

Ƭ **IntegrationScheduling**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `providers`: [`IntegrationSchedulingProvider`](../wiki/IntegrationTypes#integrationschedulingprovider)[]  } ; `type`: ``"SCHEDULING"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:140

___

### IntegrationSchedulingProvider

Ƭ **IntegrationSchedulingProvider**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `nylasAccountAccessToken` | `string` |
| `nylasAccountId` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:135

___

### IntegrationTrim

Ƭ **IntegrationTrim**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `environments`: [`IntegrationTrimEnvironment`](../wiki/IntegrationTypes#integrationtrimenvironment)[]  } ; `type`: ``"TRIM"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:28

___

### IntegrationTrimEnvironment

Ƭ **IntegrationTrimEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `baseUrl` | `string` |
| `id` | `string` |
| `label` | `string` |
| `password` | `string` |
| `username` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:21

___

### IntegrationType

Ƭ **IntegrationType**: ``"CP_PAY"`` \| ``"TRIM"`` \| ``"CIVICA"`` \| ``"CP_HCMS"`` \| ``"BPOINT"`` \| ``"GEOSCAPE"`` \| ``"POINT"`` \| ``"RECAPTCHA"`` \| ``"WESTPAC_QUICK_WEB"`` \| ``"SCHEDULING"`` \| ``"FRESHDESK"`` \| ``"MAILGUN"``

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:1

___

### IntegrationWestpacQuickWeb

Ƭ **IntegrationWestpacQuickWeb**: [`IntegrationBase`](../wiki/IntegrationTypes#integrationbase) & { `configuration`: { `environments`: [`IntegrationWestpacQuickWebEnvironment`](../wiki/IntegrationTypes#integrationwestpacquickwebenvironment)[]  } ; `type`: ``"WESTPAC_QUICK_WEB"``  }

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:114

___

### IntegrationWestpacQuickWebEnvironment

Ƭ **IntegrationWestpacQuickWebEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `communityCode` | `string` |
| `id` | `string` |
| `isTestMode` | `boolean` |
| `label` | `string` |
| `password` | `string` |
| `supplierBusinessCode` | `string` |
| `username` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/integrations.d.ts:105
