# Namespace: ApprovalTypes

## Table of contents

### Type Aliases

- [BaseFormSubmissionApproval](../wiki/ApprovalTypes#baseformsubmissionapproval)
- [FormApprovalCannedResponse](../wiki/ApprovalTypes#formapprovalcannedresponse)
- [FormApprovalFlowInstance](../wiki/ApprovalTypes#formapprovalflowinstance)
- [FormApprovalFlowInstanceStep](../wiki/ApprovalTypes#formapprovalflowinstancestep)
- [FormApprovalFlowStep](../wiki/ApprovalTypes#formapprovalflowstep)
- [FormApprovalFlowStepBase](../wiki/ApprovalTypes#formapprovalflowstepbase)
- [FormApprovalWebhook](../wiki/ApprovalTypes#formapprovalwebhook)
- [FormApprovalWebhookEvent](../wiki/ApprovalTypes#formapprovalwebhookevent)
- [FormApprovalWebhookEventRecord](../wiki/ApprovalTypes#formapprovalwebhookeventrecord)
- [FormSubmissionApproval](../wiki/ApprovalTypes#formsubmissionapproval)
- [FormSubmissionApprovalNote](../wiki/ApprovalTypes#formsubmissionapprovalnote)
- [NewFormApprovalFlowInstance](../wiki/ApprovalTypes#newformapprovalflowinstance)
- [NewFormApprovalWebhook](../wiki/ApprovalTypes#newformapprovalwebhook)
- [NewFormApprovalWebhookEventRecord](../wiki/ApprovalTypes#newformapprovalwebhookeventrecord)
- [NewFormSubmissionApproval](../wiki/ApprovalTypes#newformsubmissionapproval)
- [NewFormSubmissionApprovalNote](../wiki/ApprovalTypes#newformsubmissionapprovalnote)

## Type Aliases

### BaseFormSubmissionApproval

Ƭ **BaseFormSubmissionApproval**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `additionalNotes?` | [`FormSubmissionApprovalNote`](../wiki/ApprovalTypes#formsubmissionapprovalnote)[] | The id of a form that should be submitted with approval |
| `approvalFormId?` | `number` | The id of a form that should be submitted with approval |
| `approvalFormSubmissionId?` | `string` | The id of a submission that was submitted with approval |
| `cannedResponseKey?` | `string` | Key to associate a canned response with an approval to allow for reporting |
| `formApprovalFlowInstanceId` | `number` | The unique identifier for the FormApprovalFlowInstance of this approval flow |
| `group` | `string` | The group assigned to the approval |
| `internalNotes?` | `string` | Internal notes that are not seen by the user that submitted the form |
| `notes?` | `string` | Notes sent to the use that submitted the form |
| `notificationEmailAddress?` | `string`[] | The email addresses of the users to be notified of the result |
| `stepLabel` | `string` | The unique label for the step |
| `updatedBy?` | `string` | The username of the user that updated the approval |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:117

___

### FormApprovalCannedResponse

Ƭ **FormApprovalCannedResponse**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `key` | `string` | The unique key for the response to allow for reporting |
| `label` | `string` | The human readable text to represent the response |
| `notes` | `string` | The text to prefill as the notes for an approval (should respect line breaks) |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:206

___

### FormApprovalFlowInstance

Ƭ **FormApprovalFlowInstance**: [`NewFormApprovalFlowInstance`](../wiki/ApprovalTypes#newformapprovalflowinstance) & { `createdAt`: `string` ; `id`: `number` ; `lastUpdatedBy?`: `string` ; `updatedAt`: `string`  }

### Example

```json
{
  "id": "a2fgdc5g-79c8-4f97-8d92-cde64b34956s",
  "formId": 1,
  "submissionId": "c1f0f27b-4289-4ce5-9807-bf84971991aa",
  "steps": [],
  "isLatest": true,
  "status": "APPROVED",
  "createdAt": "2021-08-06T12:00:00.00Z",
  "updatedAt": "2021-08-06T12:00:00.00Z",
  "previousFormSubmissionApprovalId": "a2fgdc5g-79c8-4f97-8d92-cde64b34956s",
  "lastUpdatedBy": "username"
}
```

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:88

___

### FormApprovalFlowInstanceStep

Ƭ **FormApprovalFlowInstanceStep**: [`FormApprovalFlowStepBase`](../wiki/ApprovalTypes#formapprovalflowstepbase) & { `isSkipped`: `boolean`  }

### Example

```json
{
  "group": "group 1",
  "label": "Step 1",
  "isSkipped": false,
  "isConditional": true,
  "requiresAllConditionalPredicates": true,
  "conditionalPredicates": []
}
```

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:37

___

### FormApprovalFlowStep

Ƭ **FormApprovalFlowStep**: [`FormApprovalFlowStepBase`](../wiki/ApprovalTypes#formapprovalflowstepbase) & { `conditionalPredicates?`: [`ConditionalPredicate`](../wiki/ConditionTypes#conditionalpredicate)[] ; `isConditional?`: `boolean` ; `requiresAllConditionalPredicates?`: `boolean`  }

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:15

___

### FormApprovalFlowStepBase

Ƭ **FormApprovalFlowStepBase**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `approvalFormId?` | `number` | The id of a form that should be submitted with approval |
| `clarificationRequestEmailTemplateId?` | `number` | The id of an email template to use for clarification request emails |
| `group` | `string` | The group that will be assigned an approval for this step |
| `label` | `string` | The unique label for the step |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:5

___

### FormApprovalWebhook

Ƭ **FormApprovalWebhook**: [`NewFormApprovalWebhook`](../wiki/ApprovalTypes#newformapprovalwebhook) & { `createdAt`: `string` ; `id`: `number` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:200

___

### FormApprovalWebhookEvent

Ƭ **FormApprovalWebhookEvent**: ``"FORM_SUBMISSION_CREATED"`` \| ``"CLARIFICATION_SUBMISSION_CREATED"`` \| ``"STEP_CREATED"`` \| ``"STEP_APPROVED"`` \| ``"STEP_CLOSED"`` \| ``"STEP_CLARIFICATION_REQUIRED"`` \| ``"APPROVAL_APPROVED"`` \| ``"APPROVAL_REOPENED"`` \| ``"NOTE_CREATED"`` \| ``"NOTE_UPDATED"`` \| ``"NOTE_DELETED"``

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:177

___

### FormApprovalWebhookEventRecord

Ƭ **FormApprovalWebhookEventRecord**: [`NewFormApprovalWebhookEventRecord`](../wiki/ApprovalTypes#newformapprovalwebhookeventrecord) & { `createdAt`: `string` ; `id`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:231

___

### FormSubmissionApproval

Ƭ **FormSubmissionApproval**: [`BaseFormSubmissionApproval`](../wiki/ApprovalTypes#baseformsubmissionapproval) & { `createdAt`: `string` ; `id`: `string` ; `status`: ``"PENDING"`` \| ``"APPROVED"`` \| ``"CLARIFICATION_REQUIRED"`` \| ``"CLOSED"`` ; `updatedAt`: `string`  }

### Example

```json
{
  "id": "a2fgdc5g-79c8-4f97-8d92-cde64b34956s",
  "formApprovalFlowInstanceId": 1,
  "group": "group1",
  "stepLabel": "Step 1",
  "status": "APPROVED",
  "createdAt": "2021-08-06T12:00:00.00Z",
  "updatedAt": "2021-08-06T12:00:00.00Z",
  "notificationEmailAddress": ["username@oneblink.io"],
  "notes": "Notes",
  "internalNotes": "Internal Notes",
  "updatedBy": "username"
}
```

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:166

___

### FormSubmissionApprovalNote

Ƭ **FormSubmissionApprovalNote**: [`NewFormSubmissionApprovalNote`](../wiki/ApprovalTypes#newformsubmissionapprovalnote) & { `createdAt`: `string` ; `createdBy`: [`UserProfile`](../wiki/MiscTypes.UserProfile) ; `id`: `string` ; `lastUpdatedBy`: [`UserProfile`](../wiki/MiscTypes.UserProfile) ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:104

___

### NewFormApprovalFlowInstance

Ƭ **NewFormApprovalFlowInstance**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `approvalsFormsAppId` | `number` | The unique identifier for the Approvals Forms App associated with the approval |
| `formId` | `number` | The unique identifier for the form that was submitted for approval |
| `isLatest` | `boolean` | Indicates if the instance is the latest for single submission after clarification requests |
| `previousFormSubmissionApprovalId?` | `string` | The unique identifier for the previous FormSubmissionApproval that lead to this approval flow |
| `status` | ``"PENDING"`` \| ``"CLARIFICATION_RECEIVED"`` \| ``"APPROVED"`` \| ``"CLARIFICATION_REQUIRED"`` \| ``"CLOSED"`` | The status of the approval |
| `steps` | [`FormApprovalFlowInstanceStep`](../wiki/ApprovalTypes#formapprovalflowinstancestep)[] | An array of the FormApprovalFlowInstanceSteps |
| `submissionId` | `string` | The unique identifier for the submission being approved |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:42

___

### NewFormApprovalWebhook

Ƭ **NewFormApprovalWebhook**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `endpoint` | [`EndpointConfiguration`](../wiki/FormTypes#endpointconfiguration) |
| `formIds?` | `number`[] |
| `formsAppId` | `number` |
| `isEnabled` | `boolean` |
| `label` | `string` |
| `secret` | `string` |
| `webhookEvents` | [`FormApprovalWebhookEvent`](../wiki/ApprovalTypes#formapprovalwebhookevent)[] |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:190

___

### NewFormApprovalWebhookEventRecord

Ƭ **NewFormApprovalWebhookEventRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `endpointStatus?` | `number` |
| `error?` | `string` |
| `event` | { `formApprovalFlowInstanceId?`: `number` ; `formSubmissionApprovalId?`: `string` ; `noteId?`: `string` ; `secret`: `string` ; `type`: [`FormApprovalWebhookEvent`](../wiki/ApprovalTypes#formapprovalwebhookevent)  } |
| `event.formApprovalFlowInstanceId?` | `number` |
| `event.formSubmissionApprovalId?` | `string` |
| `event.noteId?` | `string` |
| `event.secret` | `string` |
| `event.type` | [`FormApprovalWebhookEvent`](../wiki/ApprovalTypes#formapprovalwebhookevent) |
| `finishedAt?` | `string` |
| `formApprovalFlowInstanceId` | `number` |
| `formApprovalWebhookId` | `number` |
| `stage` | ``"APPROVAL"`` \| ``"REPLAY"`` |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:215

___

### NewFormSubmissionApproval

Ƭ **NewFormSubmissionApproval**: [`BaseFormSubmissionApproval`](../wiki/ApprovalTypes#baseformsubmissionapproval) & { `status`: ``"PENDING"`` \| ``"CLARIFICATION_REQUIRED"`` \| ``"APPROVED"``  }

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:142

___

### NewFormSubmissionApprovalNote

Ƭ **NewFormSubmissionApprovalNote**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `note` | `string` | The note text |

#### Defined in

node_modules/@oneblink/types/typescript/approvals.d.ts:99
