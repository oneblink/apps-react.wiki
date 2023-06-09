# Namespace: APITypes

## Table of contents

### Type Aliases

- [API](../wiki/APITypes#api)
- [APIDeploymentPayload](../wiki/APITypes#apideploymentpayload)
- [APIEnvironment](../wiki/APITypes#apienvironment)
- [APIEnvironmentCorsConfiguration](../wiki/APITypes#apienvironmentcorsconfiguration)
- [APIEnvironmentMetricsSearchParameters](../wiki/APITypes#apienvironmentmetricssearchparameters)
- [APIEnvironmentNetworkConfiguration](../wiki/APITypes#apienvironmentnetworkconfiguration)
- [APIEnvironmentRoute](../wiki/APITypes#apienvironmentroute)

## Type Aliases

### API

Ƭ **API**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createdAt` | `string` |
| `environments?` | [`APIEnvironment`](../wiki/APITypes#apienvironment)[] |
| `executionIamRole` | `string` |
| `id` | `string` |
| `links` | { `awsAccounts`: `string` ; `organisations`: `string`  } |
| `links.awsAccounts` | `string` |
| `links.organisations` | `string` |
| `vpcSecurityGroupIds?` | `string` |
| `vpcSubnetIds?` | `string` |
| `whiteListedEmails?` | `string`[] |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:19

___

### APIDeploymentPayload

Ƭ **APIDeploymentPayload**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cors` | `boolean` \| [`APIEnvironmentCorsConfiguration`](../wiki/APITypes#apienvironmentcorsconfiguration) |
| `env` | `string` |
| `handler` | `string` |
| `memorySize?` | `number` |
| `network` | [`APIEnvironmentNetworkConfiguration`](../wiki/APITypes#apienvironmentnetworkconfiguration) \| ``null`` \| `undefined` |
| `routes` | { `module`: `string` ; `route`: `string`  }[] |
| `runtime` | `string` |
| `s3` | [`S3ObjectCredentials`](../wiki/AWSTypes#s3objectcredentials)[``"s3"``] |
| `scope` | `string` |
| `timeout` | `number` |
| `variables` | { `[key: string]`: `string`;  } |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:46

___

### APIEnvironment

Ƭ **APIEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `apiId` | `string` |
| `cors` | [`APIEnvironmentCorsConfiguration`](../wiki/APITypes#apienvironmentcorsconfiguration) \| `boolean` |
| `environment` | `string` |
| `lastDeployment` | `string` |
| `routes` | [`APIEnvironmentRoute`](../wiki/APITypes#apienvironmentroute)[] |
| `status?` | ``"Warning"`` \| ``"Error"`` \| ``"Okay"`` \| ``"Unknown"`` |
| `vpcSecurityGroupIds?` | `string` |
| `vpcSubnetIds?` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:8

___

### APIEnvironmentCorsConfiguration

Ƭ **APIEnvironmentCorsConfiguration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `credentials?` | `boolean` |
| `exposedHeaders?` | `string`[] |
| `headers?` | `string`[] |
| `maxAge?` | `number` |
| `origins?` | `string`[] |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:33

___

### APIEnvironmentMetricsSearchParameters

Ƭ **APIEnvironmentMetricsSearchParameters**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `endTime` | `string` |
| `period` | `number` |
| `startTime` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:65

___

### APIEnvironmentNetworkConfiguration

Ƭ **APIEnvironmentNetworkConfiguration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `vpcSecurityGroups` | `string`[] |
| `vpcSubnets` | `string`[] |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:41

___

### APIEnvironmentRoute

Ƭ **APIEnvironmentRoute**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `module` | `string` |
| `route` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/api.ts:3
