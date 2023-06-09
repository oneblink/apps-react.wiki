# Namespace: CDNTypes

## Table of contents

### Interfaces

- [WebApp](../wiki/CDNTypes.WebApp)

### Type Aliases

- [NewWebAppEnvironment](../wiki/CDNTypes#newwebappenvironment)
- [NewWebAppEnvironmentDistributionConfiguration](../wiki/CDNTypes#newwebappenvironmentdistributionconfiguration)
- [WebAppEnvironment](../wiki/CDNTypes#webappenvironment)

## Type Aliases

### NewWebAppEnvironment

Ƭ **NewWebAppEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `distributionConfiguration` | [`NewWebAppEnvironmentDistributionConfiguration`](../wiki/CDNTypes#newwebappenvironmentdistributionconfiguration) |
| `environment` | `string` |
| `webAppId` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/cdn.d.ts:30

___

### NewWebAppEnvironmentDistributionConfiguration

Ƭ **NewWebAppEnvironmentDistributionConfiguration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `brandedDomain` | `string` |
| `customDomain?` | { `acm`: { `certificateArn`: `string` ; `dnsValidation`: { `name`: `string` ; `type`: `string` ; `value`: `string`  }  } ; `domain`: `string` ; `isComplete`: `boolean`  } |
| `customDomain.acm` | { `certificateArn`: `string` ; `dnsValidation`: { `name`: `string` ; `type`: `string` ; `value`: `string`  }  } |
| `customDomain.acm.certificateArn` | `string` |
| `customDomain.acm.dnsValidation` | { `name`: `string` ; `type`: `string` ; `value`: `string`  } |
| `customDomain.acm.dnsValidation.name` | `string` |
| `customDomain.acm.dnsValidation.type` | `string` |
| `customDomain.acm.dnsValidation.value` | `string` |
| `customDomain.domain` | `string` |
| `customDomain.isComplete` | `boolean` |
| `disableSecurityResponseHeaders?` | `boolean` |
| `isSinglePageApplication?` | `boolean` |

#### Defined in

node_modules/@oneblink/types/typescript/cdn.d.ts:12

___

### WebAppEnvironment

Ƭ **WebAppEnvironment**: [`NewWebAppEnvironment`](../wiki/CDNTypes#newwebappenvironment) & { `distributionConfiguration`: [`NewWebAppEnvironmentDistributionConfiguration`](../wiki/CDNTypes#newwebappenvironmentdistributionconfiguration) & { `distributionId`: `string` ; `domainName`: `string`  } ; `lastDeployment`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/cdn.d.ts:36
