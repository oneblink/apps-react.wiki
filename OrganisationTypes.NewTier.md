# Interface: NewTier

[OrganisationTypes](../wiki/OrganisationTypes).NewTier

## Table of contents

### Properties

- [awsDimensionAPIName](../wiki/OrganisationTypes.NewTier#awsdimensionapiname)
- [isTrialTier](../wiki/OrganisationTypes.NewTier#istrialtier)
- [name](../wiki/OrganisationTypes.NewTier#name)
- [tierData](../wiki/OrganisationTypes.NewTier#tierdata)

## Properties

### awsDimensionAPIName

• `Optional` **awsDimensionAPIName**: `string`

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:88

___

### isTrialTier

• **isTrialTier**: `boolean`

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:87

___

### name

• **name**: `string`

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:63

___

### tierData

• **tierData**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `allowApprovalsSolution?` | `boolean` |
| `allowFormsAppCustomDomains` | `boolean` |
| `allowFormsAppMenu` | `boolean` |
| `allowFormsAppPWASettings` | `boolean` |
| `allowVolunteersSolution?` | `boolean` |
| `availableFormPostSubmissionActions?` | ``null`` \| [`FormPostSubmissionAction`](../wiki/FormTypes#formpostsubmissionaction)[] |
| `availableFormSubmissionEvents?` | ``null`` \| (``"CALLBACK"`` \| ``"POWER_AUTOMATE_FLOW"`` \| ``"PDF"`` \| ``"ONEBLINK_API"`` \| ``"TRIM"`` \| ``"CP_HCMS"`` \| ``"CIVICA_CRM"`` \| ``"EMAIL"`` \| ``"FRESHDESK_CREATE_TICKET"`` \| ``"FRESHDESK_ADD_NOTE_TO_TICKET"`` \| ``"SCHEDULING"`` \| ``"CP_PAY"`` \| ``"BPOINT"`` \| ``"WESTPAC_QUICK_WEB"``)[] |
| `maximumAPIHostingInstances` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumAppUsers` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumAuthenticatedFormSubmissions` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumCDNHostingInstances` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumConsoleUsers` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumDeveloperKeys` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormAppsEnvironments` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormElementLookups` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormElementOptionsSets` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormStoreAppUsers` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormStoreForms` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormSubmissions` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumFormsApps` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |
| `maximumSchedulingCalendars` | [`TierLimitation`](../wiki/OrganisationTypes#tierlimitation) |

#### Defined in

node_modules/@oneblink/types/typescript/organisations.d.ts:64
