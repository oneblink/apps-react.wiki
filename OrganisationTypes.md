# Namespace: OrganisationTypes

## Table of contents

### Interfaces

- [AWSAccount](../wiki/OrganisationTypes.AWSAccount)
- [NewFormRetentionPolicy](../wiki/OrganisationTypes.NewFormRetentionPolicy)
- [NewTier](../wiki/OrganisationTypes.NewTier)

### Type Aliases

- [AuditRecord](../wiki/OrganisationTypes#auditrecord)
- [AuditRecordType](../wiki/OrganisationTypes#auditrecordtype)
- [FormRetentionPolicy](../wiki/OrganisationTypes#formretentionpolicy)
- [NewAuditRecord](../wiki/OrganisationTypes#newauditrecord)
- [NewOrganisation](../wiki/OrganisationTypes#neworganisation)
- [NewProductNotification](../wiki/OrganisationTypes#newproductnotification)
- [Organisation](../wiki/OrganisationTypes#organisation)
- [ProductNotification](../wiki/OrganisationTypes#productnotification)
- [Tier](../wiki/OrganisationTypes#tier)
- [TierLimitation](../wiki/OrganisationTypes#tierlimitation)

## Type Aliases

### AuditRecord

Ƭ **AuditRecord**: [`NewAuditRecord`](../wiki/OrganisationTypes#newauditrecord) & { `createdAt`: `string` ; `id`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:171

___

### AuditRecordType

Ƭ **AuditRecordType**: ``"Organisation"`` \| ``"OrganisationDeleteRequest"`` \| ``"OrganisationDataRetention"`` \| ``"EnableAwsBilling"`` \| ``"ExtendTrial"`` \| ``"Key"`` \| ``"API"`` \| ``"APIEnvironment"`` \| ``"APIEnvironmentLogs"`` \| ``"APIEnvironmentMetrics"`` \| ``"APIEnvironmentServe"`` \| ``"FormsAppEnvironment"`` \| ``"FormsAppEnvironmentApproverGroup"`` \| ``"FormElementDynamicOptionSet"`` \| ``"FormElementLookup"`` \| ``"Form"`` \| ``"FormJsonSchema"`` \| ``"WebApp"`` \| ``"WebAppEnvironment"`` \| ``"WebAppEnvironmentCustomDomain"`` \| ``"WebAppEnvironmentCustomDomainCertificate"`` \| ``"FormsApp"`` \| ``"FormsAppStyles"`` \| ``"FormsAppUser"`` \| ``"FormsAppRequestAccess"`` \| ``"FormsAppHostnameConfiguration"`` \| ``"FormsAppHostnameConfigurationCertificate"`` \| ``"Job"`` \| ``"FormSubmissionMeta"`` \| ``"FormSubmission"`` \| ``"FormSubmissionUrl"`` \| ``"FormSubmissionExtract"`` \| ``"FormSubmissionStatistics"`` \| ``"FormWorkflowEventReplay"`` \| ``"WebhookSubscription"`` \| ``"Role"`` \| ``"TeamMember"`` \| ``"FormsAppDraft"`` \| ``"FormsAppUserSubscription"`` \| ``"FormsAppSendingAddress"`` \| ``"FormsAppSendingAddressResend"`` \| ``"Integration"`` \| ``"FormApprovalFlowInstance"`` \| ``"FormSubmissionApproval"`` \| ``"FormApprovalWebhook"`` \| ``"FormRetentionPolicy"`` \| ``"EmailTemplate"`` \| ``"SchedulingBooking"`` \| ``"FormSubmissionPayment"`` \| ``"FormSubmissionAttachment"`` \| ``"FormSubmissionAttachmentUrl"`` \| ``"Audit"`` \| ``"AccountAsset"`` \| ``"FormsAppSamlIdentityProvider"`` \| ``"FormStore"`` \| ``"FormStoreExport"`` \| ``"FormStoreFormDefinition"`` \| ``"FormSubmissionApprovalAdditionalNote"`` \| ``"FormApprovalWebhookEventReplay"``

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:97

___

### FormRetentionPolicy

Ƭ **FormRetentionPolicy**: [`NewFormRetentionPolicy`](../wiki/OrganisationTypes.NewFormRetentionPolicy) & { `createdAt`: `string` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:10

___

### NewAuditRecord

Ƭ **NewAuditRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `key?` | { `id`: `string` ; `name`: `string`  } |
| `key.id` | `string` |
| `key.name` | `string` |
| `operation` | ``"VIEW"`` \| ``"CREATE"`` \| ``"UPDATE"`` \| ``"DELETE"`` \| ``"SEARCH"`` |
| `organisationId` | `string` |
| `recordId` | `Record`<`string`, `unknown`\> |
| `recordLabel?` | `string` |
| `type` | [`AuditRecordType`](../wiki/OrganisationTypes#auditrecordtype) |
| `user?` | [`UserProfile`](../wiki/MiscTypes.UserProfile) |

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:158

___

### NewOrganisation

Ƭ **NewOrganisation**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `apiHostingAwsAccountId` | `string` |
| `assetsS3Bucket` | `string` |
| `attachmentLinkExpiryDaysOverride?` | `number` |
| `awsCustomerId?` | `string` |
| `cdnHostingAwsAccountId` | `string` |
| `draftDataRetentionDays?` | `number` \| ``null`` |
| `formStoreFormIds?` | `number`[] |
| `name` | `string` |
| `prefillDataRetentionDays?` | `number` \| ``null`` |
| `retainDraftData` | `boolean` |
| `retainPrefillData` | `boolean` |
| `retainSubmissionData` | `boolean` |
| `slug` | `string` |
| `submissionDataRetentionDays?` | `number` \| ``null`` |
| `tags?` | `string`[] \| ``null`` |
| `tierId` | `number` |
| `tierOverrides?` | `Partial`<[`NewTier`](../wiki/OrganisationTypes.NewTier)[``"tierData"``]\> |
| `timezone?` | `string` |
| `trialExpiry?` | `string` \| ``null`` |

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:15

___

### NewProductNotification

Ƭ **NewProductNotification**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `body` | `string` |
| `expiresAt` | `string` |
| `imageAlt?` | `string` |
| `imageUrl` | `string` |
| `linkText?` | `string` |
| `linkUrl?` | `string` |
| `publishedAt` | `string` |
| `title` | `string` |
| `type` | ``"FEATURE"`` \| ``"BUG_FIX"`` \| ``"ANNOUNCEMENT"`` |

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:176

___

### Organisation

Ƭ **Organisation**: [`NewOrganisation`](../wiki/OrganisationTypes#neworganisation) & { `createdAt`: `string` ; `id`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:37

___

### ProductNotification

Ƭ **ProductNotification**: [`NewProductNotification`](../wiki/OrganisationTypes#newproductnotification) & { `createdAt`: `string` ; `id`: `number` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:188

___

### Tier

Ƭ **Tier**: [`NewTier`](../wiki/OrganisationTypes.NewTier) & { `createdAt`: `string` ; `id`: `number` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:91

___

### TierLimitation

Ƭ **TierLimitation**: { `unlimited`: ``true``  } \| { `limit`: `number` ; `unlimited`: ``false``  }

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:53
