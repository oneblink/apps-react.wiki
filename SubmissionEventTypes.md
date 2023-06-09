# Namespace: SubmissionEventTypes

## Table of contents

### Interfaces

- [S3SubmissionTags](../wiki/SubmissionEventTypes.S3SubmissionTags)

### Type Aliases

- [ApprovalFormsInclusionConfiguration](../wiki/SubmissionEventTypes#approvalformsinclusionconfiguration)
- [BPOINTSubmissionEvent](../wiki/SubmissionEventTypes#bpointsubmissionevent)
- [BaseFormSubmissionProcessing](../wiki/SubmissionEventTypes#baseformsubmissionprocessing)
- [CPHCMSSubmissionEvent](../wiki/SubmissionEventTypes#cphcmssubmissionevent)
- [CPPaySubmissionEvent](../wiki/SubmissionEventTypes#cppaysubmissionevent)
- [CallbackSubmissionEvent](../wiki/SubmissionEventTypes#callbacksubmissionevent)
- [CivicaCrmSubmissionEvent](../wiki/SubmissionEventTypes#civicacrmsubmissionevent)
- [CivicaCrmSubmissionEventMapping](../wiki/SubmissionEventTypes#civicacrmsubmissioneventmapping)
- [CivicaCustomerContactMethod](../wiki/SubmissionEventTypes#civicacustomercontactmethod)
- [CivicaRecord](../wiki/SubmissionEventTypes#civicarecord)
- [EmailConfiguration](../wiki/SubmissionEventTypes#emailconfiguration)
- [EmailOnlySubmissionEvent](../wiki/SubmissionEventTypes#emailonlysubmissionevent)
- [FormEvent](../wiki/SubmissionEventTypes#formevent)
- [FormEventBase](../wiki/SubmissionEventTypes#formeventbase)
- [FormEventConditional](../wiki/SubmissionEventTypes#formeventconditional)
- [FormEventType](../wiki/SubmissionEventTypes#formeventtype)
- [FormPaymentEvent](../wiki/SubmissionEventTypes#formpaymentevent)
- [FormPaymentEventType](../wiki/SubmissionEventTypes#formpaymenteventtype)
- [FormSchedulingEvent](../wiki/SubmissionEventTypes#formschedulingevent)
- [FormSchedulingEventType](../wiki/SubmissionEventTypes#formschedulingeventtype)
- [FormSubmissionProcessing](../wiki/SubmissionEventTypes#formsubmissionprocessing)
- [FormSubmissionProcessingEvent](../wiki/SubmissionEventTypes#formsubmissionprocessingevent)
- [FormSubmissionProcessingFormStore](../wiki/SubmissionEventTypes#formsubmissionprocessingformstore)
- [FormSubmissionProcessingJob](../wiki/SubmissionEventTypes#formsubmissionprocessingjob)
- [FormWorkflowEvent](../wiki/SubmissionEventTypes#formworkflowevent)
- [FormWorkflowEventType](../wiki/SubmissionEventTypes#formworkfloweventtype)
- [FreshdeskAddNoteToTicketSubmissionEvent](../wiki/SubmissionEventTypes#freshdeskaddnotetoticketsubmissionevent)
- [FreshdeskCreateTicketSubmissionEvent](../wiki/SubmissionEventTypes#freshdeskcreateticketsubmissionevent)
- [FreshdeskSubmissionEventFieldMapping](../wiki/SubmissionEventTypes#freshdesksubmissioneventfieldmapping)
- [NewWebhookSubscription](../wiki/SubmissionEventTypes#newwebhooksubscription)
- [OneBlinkAPISubmissionEvent](../wiki/SubmissionEventTypes#oneblinkapisubmissionevent)
- [OneBlinkAPISubmissionEventConfiguration](../wiki/SubmissionEventTypes#oneblinkapisubmissioneventconfiguration)
- [PDFConfiguration](../wiki/SubmissionEventTypes#pdfconfiguration)
- [PdfSubmissionEvent](../wiki/SubmissionEventTypes#pdfsubmissionevent)
- [PdfSubmissionEventEmailTemplateMapping](../wiki/SubmissionEventTypes#pdfsubmissioneventemailtemplatemapping)
- [PowerAutomateFlowSubmissionEvent](../wiki/SubmissionEventTypes#powerautomateflowsubmissionevent)
- [SchedulingSubmissionEvent](../wiki/SubmissionEventTypes#schedulingsubmissionevent)
- [TrimSubmissionEvent](../wiki/SubmissionEventTypes#trimsubmissionevent)
- [TrimUriOption](../wiki/SubmissionEventTypes#trimurioption)
- [WebhookSubmissionEventPayload](../wiki/SubmissionEventTypes#webhooksubmissioneventpayload)
- [WebhookSubscription](../wiki/SubmissionEventTypes#webhooksubscription)
- [WestpacQuickWebSubmissionEvent](../wiki/SubmissionEventTypes#westpacquickwebsubmissionevent)

## Type Aliases

### ApprovalFormsInclusionConfiguration

Ƭ **ApprovalFormsInclusionConfiguration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `approvalFormsInclusion?` | { `value`: ``"ALL"``  } \| { `approvalStepLabels`: `string`[] ; `value`: ``"PARTIAL"``  } |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:21

___

### BPOINTSubmissionEvent

Ƭ **BPOINTSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: { `crn2?`: `string` ; `crn3?`: `string` ; `elementId`: `string` ; `environmentId`: `string`  } ; `type`: ``"BPOINT"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:242

___

### BaseFormSubmissionProcessing

Ƭ **BaseFormSubmissionProcessing**: { `bucketName`: `string` ; `externalId?`: `string` ; `formId`: `number` ; `formsAppEnvironmentId`: `number` ; `formsAppId`: `number` ; `isDraft`: `boolean` ; `key`: `string` ; `keyId?`: `string` ; `organisationId`: `string` ; `submissionId`: `string` ; `submissionTimestamp`: `string` ; `timezone`: `string` ; `user?`: [`UserProfile`](../wiki/MiscTypes.UserProfile)  } & [`S3SubmissionTags`](../wiki/SubmissionEventTypes.S3SubmissionTags)

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:400

___

### CPHCMSSubmissionEvent

Ƭ **CPHCMSSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`PDFConfiguration`](../wiki/SubmissionEventTypes#pdfconfiguration) & { `categories?`: { `id`: `string` ; `name`: `string`  }[] ; `contentTypeName`: `string` ; `encryptPdf?`: `boolean` ; `encryptedElementIds?`: `string`[] ; `tags?`: `string`[]  } ; `type`: ``"CP_HCMS"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:210

___

### CPPaySubmissionEvent

Ƭ **CPPaySubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: { `elementId`: `string` ; `gatewayId`: `string`  } ; `type`: ``"CP_PAY"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:229

___

### CallbackSubmissionEvent

Ƭ **CallbackSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: { `secret`: `string` ; `url`: `string`  } ; `type`: ``"CALLBACK"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:32

___

### CivicaCrmSubmissionEvent

Ƭ **CivicaCrmSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`PDFConfiguration`](../wiki/SubmissionEventTypes#pdfconfiguration) & { `civicaCategory`: [`CivicaRecord`](../wiki/SubmissionEventTypes#civicarecord) ; `civicaCustomerContactMethod`: [`CivicaCustomerContactMethod`](../wiki/SubmissionEventTypes#civicacustomercontactmethod) ; `environmentId`: `string` ; `mapping`: [`CivicaCrmSubmissionEventMapping`](../wiki/SubmissionEventTypes#civicacrmsubmissioneventmapping)[]  } ; `type`: ``"CIVICA_CRM"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:198

___

### CivicaCrmSubmissionEventMapping

Ƭ **CivicaCrmSubmissionEventMapping**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `civicaCategoryItemNumber` | `number` | The item number of the civica category to map the OB form field to. |
| `formElementId` | `string` | The elementId of the field to map to the civica category. |
| `isDescription` | `boolean` | - |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:191

___

### CivicaCustomerContactMethod

Ƭ **CivicaCustomerContactMethod**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `code` | `string` |
| `description` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:186

___

### CivicaRecord

Ƭ **CivicaRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `id` | `number` |
| `label` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:182

___

### EmailConfiguration

Ƭ **EmailConfiguration**: [`ApprovalFormsInclusionConfiguration`](../wiki/SubmissionEventTypes#approvalformsinclusionconfiguration) & { `bccEmail?`: `string`[] ; `ccEmail?`: `string`[] ; `email?`: `string` ; `emailSubjectLine?`: `string` ; `emailTemplate?`: { `id`: `number` ; `mapping`: [`PdfSubmissionEventEmailTemplateMapping`](../wiki/SubmissionEventTypes#pdfsubmissioneventemailtemplatemapping)[]  } ; `toEmail?`: `string`[]  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:100

___

### EmailOnlySubmissionEvent

Ƭ **EmailOnlySubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`EmailConfiguration`](../wiki/SubmissionEventTypes#emailconfiguration) ; `type`: ``"EMAIL"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:124

___

### FormEvent

Ƭ **FormEvent**: [`FormPaymentEvent`](../wiki/SubmissionEventTypes#formpaymentevent) \| [`FormSchedulingEvent`](../wiki/SubmissionEventTypes#formschedulingevent) \| [`FormWorkflowEvent`](../wiki/SubmissionEventTypes#formworkflowevent)

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:364

___

### FormEventBase

Ƭ **FormEventBase**: [`FormEventConditional`](../wiki/SubmissionEventTypes#formeventconditional) & { `label?`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:16

___

### FormEventConditional

Ƭ **FormEventConditional**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `conditionallyExecute?` | `boolean` | Whether the submission event should be conditionally executed. |
| `conditionallyExecutePredicates?` | [`ConditionalPredicate`](../wiki/ConditionTypes#conditionalpredicate)[] | Array of the conditional predicates. |
| `requiresAllConditionallyExecutePredicates?` | `boolean` | Whether the conditional execution requires all predicates to be true as opposed to one. |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:4

___

### FormEventType

Ƭ **FormEventType**: [`FormEvent`](../wiki/SubmissionEventTypes#formevent)[``"type"``]

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:373

___

### FormPaymentEvent

Ƭ **FormPaymentEvent**: [`CPPaySubmissionEvent`](../wiki/SubmissionEventTypes#cppaysubmissionevent) \| [`BPOINTSubmissionEvent`](../wiki/SubmissionEventTypes#bpointsubmissionevent) \| [`WestpacQuickWebSubmissionEvent`](../wiki/SubmissionEventTypes#westpacquickwebsubmissionevent)

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:346

___

### FormPaymentEventType

Ƭ **FormPaymentEventType**: [`FormPaymentEvent`](../wiki/SubmissionEventTypes#formpaymentevent)[``"type"``]

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:370

___

### FormSchedulingEvent

Ƭ **FormSchedulingEvent**: [`SchedulingSubmissionEvent`](../wiki/SubmissionEventTypes#schedulingsubmissionevent)

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:351

___

### FormSchedulingEventType

Ƭ **FormSchedulingEventType**: [`FormSchedulingEvent`](../wiki/SubmissionEventTypes#formschedulingevent)[``"type"``]

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:371

___

### FormSubmissionProcessing

Ƭ **FormSubmissionProcessing**<`T`\>: [`FormSubmissionProcessingEvent`](../wiki/SubmissionEventTypes#formsubmissionprocessingevent)<`T`\> \| [`FormSubmissionProcessingJob`](../wiki/SubmissionEventTypes#formsubmissionprocessingjob) \| [`FormSubmissionProcessingFormStore`](../wiki/SubmissionEventTypes#formsubmissionprocessingformstore)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `undefined` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:428

___

### FormSubmissionProcessingEvent

Ƭ **FormSubmissionProcessingEvent**<`T`\>: [`BaseFormSubmissionProcessing`](../wiki/SubmissionEventTypes#baseformsubmissionprocessing) & { `formSubmissionWorkflowEventId`: `number` ; `submissionEvent`: `T` ; `type`: ``"EVENT"``  }

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:416

___

### FormSubmissionProcessingFormStore

Ƭ **FormSubmissionProcessingFormStore**: [`BaseFormSubmissionProcessing`](../wiki/SubmissionEventTypes#baseformsubmissionprocessing) & { `type`: ``"FORM_STORE"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:424

___

### FormSubmissionProcessingJob

Ƭ **FormSubmissionProcessingJob**: [`BaseFormSubmissionProcessing`](../wiki/SubmissionEventTypes#baseformsubmissionprocessing) & { `type`: ``"JOB"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:421

___

### FormWorkflowEvent

Ƭ **FormWorkflowEvent**: [`CallbackSubmissionEvent`](../wiki/SubmissionEventTypes#callbacksubmissionevent) \| [`PowerAutomateFlowSubmissionEvent`](../wiki/SubmissionEventTypes#powerautomateflowsubmissionevent) \| [`PdfSubmissionEvent`](../wiki/SubmissionEventTypes#pdfsubmissionevent) \| [`OneBlinkAPISubmissionEvent`](../wiki/SubmissionEventTypes#oneblinkapisubmissionevent) \| [`TrimSubmissionEvent`](../wiki/SubmissionEventTypes#trimsubmissionevent) \| [`CPHCMSSubmissionEvent`](../wiki/SubmissionEventTypes#cphcmssubmissionevent) \| [`CivicaCrmSubmissionEvent`](../wiki/SubmissionEventTypes#civicacrmsubmissionevent) \| [`EmailOnlySubmissionEvent`](../wiki/SubmissionEventTypes#emailonlysubmissionevent) \| [`FreshdeskCreateTicketSubmissionEvent`](../wiki/SubmissionEventTypes#freshdeskcreateticketsubmissionevent) \| [`FreshdeskAddNoteToTicketSubmissionEvent`](../wiki/SubmissionEventTypes#freshdeskaddnotetoticketsubmissionevent)

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:352

___

### FormWorkflowEventType

Ƭ **FormWorkflowEventType**: [`FormWorkflowEvent`](../wiki/SubmissionEventTypes#formworkflowevent)[``"type"``]

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:372

___

### FreshdeskAddNoteToTicketSubmissionEvent

Ƭ **FreshdeskAddNoteToTicketSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`ApprovalFormsInclusionConfiguration`](../wiki/SubmissionEventTypes#approvalformsinclusionconfiguration) ; `type`: ``"FRESHDESK_ADD_NOTE_TO_TICKET"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:316

___

### FreshdeskCreateTicketSubmissionEvent

Ƭ **FreshdeskCreateTicketSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`ApprovalFormsInclusionConfiguration`](../wiki/SubmissionEventTypes#approvalformsinclusionconfiguration) & { `mapping`: [`FreshdeskSubmissionEventFieldMapping`](../wiki/SubmissionEventTypes#freshdesksubmissioneventfieldmapping)[]  } ; `type`: ``"FRESHDESK_CREATE_TICKET"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:306

___

### FreshdeskSubmissionEventFieldMapping

Ƭ **FreshdeskSubmissionEventFieldMapping**: { `freshdeskFieldName`: `string`  } & { `formElementId`: `string` ; `mapping`: [`FreshdeskSubmissionEventFieldMapping`](../wiki/SubmissionEventTypes#freshdesksubmissioneventfieldmapping) ; `type`: ``"FORM_FORM_ELEMENT"``  } \| { `formElementId`: `string` ; `type`: ``"FORM_ELEMENT"``  } \| { `type`: ``"VALUE"`` ; `value`: `number` \| `string` \| `boolean`  } \| { `dependentFieldValue`: { `category`: `string` ; `item`: `string` ; `subCategory`: `string`  } ; `type`: ``"DEPENDENT_FIELD_VALUE"``  } \| { `type`: ``"SUBMISSION_ID"``  } \| { `type`: ``"EXTERNAL_ID"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:274

___

### NewWebhookSubscription

Ƭ **NewWebhookSubscription**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `callbackUrl` | `string` |
| `formId?` | `number` |
| `keyId` | `string` |
| `label?` | `string` |
| `organisationId` | `string` |
| `trigger?` | ``"AFTER_SUBMISSION"`` \| ``"AFTER_APPROVAL"`` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:375

___

### OneBlinkAPISubmissionEvent

Ƭ **OneBlinkAPISubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`OneBlinkAPISubmissionEventConfiguration`](../wiki/SubmissionEventTypes#oneblinkapisubmissioneventconfiguration) ; `type`: ``"ONEBLINK_API"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:143

___

### OneBlinkAPISubmissionEventConfiguration

Ƭ **OneBlinkAPISubmissionEventConfiguration**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `apiEnvironment` | `string` | The environment of the specified OneBlink hosted API to recieve the callback. |
| `apiEnvironmentRoute` | `string` | The route of the specified API and Environment to recieve the callback payload. |
| `apiId` | `string` | The ID of the OneBlink hosted API that a callback is made to on submission. |
| `secret?` | `string` | Secret string used for verifying the authenticity of the request made from the OneBlink system. |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:129

___

### PDFConfiguration

Ƭ **PDFConfiguration**: [`ApprovalFormsInclusionConfiguration`](../wiki/SubmissionEventTypes#approvalformsinclusionconfiguration) & { `excludedCSSClasses?`: `string`[] ; `excludedElementIds?`: `string`[] ; `includeExternalIdInPdf?`: `boolean` ; `includePaymentInPdf?`: `boolean` ; `includeSubmissionIdInPdf?`: `boolean` ; `pdfFileName?`: `string` ; `usePagesAsBreaks?`: `boolean`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:75

___

### PdfSubmissionEvent

Ƭ **PdfSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`PDFConfiguration`](../wiki/SubmissionEventTypes#pdfconfiguration) & [`EmailConfiguration`](../wiki/SubmissionEventTypes#emailconfiguration) ; `type`: ``"PDF"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:119

___

### PdfSubmissionEventEmailTemplateMapping

Ƭ **PdfSubmissionEventEmailTemplateMapping**: { `mustacheTag`: `string`  } & { `formElementId`: `string` ; `type`: ``"FORM_ELEMENT"``  } \| { `text`: `string` ; `type`: ``"TEXT"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:55

___

### PowerAutomateFlowSubmissionEvent

Ƭ **PowerAutomateFlowSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: { `formId?`: `number` ; `url`: `string`  } ; `type`: ``"POWER_AUTOMATE_FLOW"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:45

___

### SchedulingSubmissionEvent

Ƭ **SchedulingSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`PDFConfiguration`](../wiki/SubmissionEventTypes#pdfconfiguration) & { `emailDescription?`: `string` ; `emailElementId?`: `string` ; `nameElementId?`: `string` ; `nylasAccountId`: `string` ; `nylasSchedulingPageId`: `number`  } ; `type`: ``"SCHEDULING"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:323

___

### TrimSubmissionEvent

Ƭ **TrimSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: [`PDFConfiguration`](../wiki/SubmissionEventTypes#pdfconfiguration) & { `actionDefinition?`: [`TrimUriOption`](../wiki/SubmissionEventTypes#trimurioption) ; `author?`: [`TrimUriOption`](../wiki/SubmissionEventTypes#trimurioption) ; `container`: [`TrimUriOption`](../wiki/SubmissionEventTypes#trimurioption) ; `environmentId`: `string` ; `groupFiles?`: `boolean` ; `location?`: [`TrimUriOption`](../wiki/SubmissionEventTypes#trimurioption) ; `recordTitle?`: `string` ; `recordType`: [`TrimUriOption`](../wiki/SubmissionEventTypes#trimurioption)  } ; `type`: ``"TRIM"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:155

___

### TrimUriOption

Ƭ **TrimUriOption**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `label` | `string` | The attribute label. |
| `uri` | `number` | The attribute uri. |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:148

___

### WebhookSubmissionEventPayload

Ƭ **WebhookSubmissionEventPayload**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `externalId?` | `string` |
| `formId` | `number` |
| `formsAppId` | `number` |
| `isDraft` | `boolean` |
| `jobId?` | `string` |
| `secret?` | `string` |
| `submissionId` | `string` |
| `submissionTimestamp` | `string` |
| `userToken?` | `string` |
| `username?` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:433

___

### WebhookSubscription

Ƭ **WebhookSubscription**: [`NewWebhookSubscription`](../wiki/SubmissionEventTypes#newwebhooksubscription) & { `createdAt`: `string` ; `id`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:383

___

### WestpacQuickWebSubmissionEvent

Ƭ **WestpacQuickWebSubmissionEvent**: [`FormEventBase`](../wiki/SubmissionEventTypes#formeventbase) & { `configuration`: { `customerReferenceNumber`: `string` ; `elementId`: `string` ; `environmentId`: `string`  } ; `type`: ``"WESTPAC_QUICK_WEB"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissionEvents.d.ts:259
