# Namespace: EmailTemplateTypes

## Table of contents

### Type Aliases

- [EmailTemplate](../wiki/EmailTemplateTypes#emailtemplate)
- [EmailTemplateEnvironment](../wiki/EmailTemplateTypes#emailtemplateenvironment)
- [NewEmailTemplate](../wiki/EmailTemplateTypes#newemailtemplate)

## Type Aliases

### EmailTemplate

Ƭ **EmailTemplate**: [`NewEmailTemplate`](../wiki/EmailTemplateTypes#newemailtemplate) & { `createdAt`: `string` ; `id`: `number` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/emailTemplates.ts:17

___

### EmailTemplateEnvironment

Ƭ **EmailTemplateEnvironment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formsAppEnvironmentId` | `number` |
| `template` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/emailTemplates.ts:1

___

### NewEmailTemplate

Ƭ **NewEmailTemplate**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `environments` | [`EmailTemplateEnvironment`](../wiki/EmailTemplateTypes#emailtemplateenvironment)[] |
| `name` | `string` |
| `organisationId` | `string` |
| `type` | ``"FORM_SUBMISSION_EVENT_PDF"`` \| ``"FORMS_APP_WELCOME_EMAIL"`` \| ``"APPROVAL_CLARIFICATION_REQUEST"`` \| ``"FORM_SUBMISSION_EVENT_EMAIL"`` |

#### Defined in

node_modules/@oneblink/types/typescript/emailTemplates.ts:6
