# Namespace: SubmissionTypes

## Table of contents

### Interfaces

- [FormSubmissionRequest](../wiki/SubmissionTypes.FormSubmissionRequest)
- [JobSearchParameters](../wiki/SubmissionTypes.JobSearchParameters)
- [NewFormsAppDraft](../wiki/SubmissionTypes.NewFormsAppDraft)
- [NewFormsAppJob](../wiki/SubmissionTypes.NewFormsAppJob)

### Type Aliases

- [BPOINTPayment](../wiki/SubmissionTypes#bpointpayment)
- [BaseFormSubmissionPayment](../wiki/SubmissionTypes#baseformsubmissionpayment)
- [CPPayPayment](../wiki/SubmissionTypes#cppaypayment)
- [DbFormStoreRecord](../wiki/SubmissionTypes#dbformstorerecord)
- [FormStoreDefinition](../wiki/SubmissionTypes#formstoredefinition)
- [FormStoreRecord](../wiki/SubmissionTypes#formstorerecord)
- [FormSubmissionAttachment](../wiki/SubmissionTypes#formsubmissionattachment)
- [FormSubmissionFileAccessToken](../wiki/SubmissionTypes#formsubmissionfileaccesstoken)
- [FormSubmissionMeta](../wiki/SubmissionTypes#formsubmissionmeta)
- [FormSubmissionPayment](../wiki/SubmissionTypes#formsubmissionpayment)
- [FormSubmissionWorkflowEvent](../wiki/SubmissionTypes#formsubmissionworkflowevent)
- [FormsAppDraft](../wiki/SubmissionTypes#formsappdraft)
- [FormsAppJob](../wiki/SubmissionTypes#formsappjob)
- [NewDbFormStoreRecord](../wiki/SubmissionTypes#newdbformstorerecord)
- [NewFormSubmissionFileAccessToken](../wiki/SubmissionTypes#newformsubmissionfileaccesstoken)
- [NewFormSubmissionMeta](../wiki/SubmissionTypes#newformsubmissionmeta)
- [NewFormSubmissionPayment](../wiki/SubmissionTypes#newformsubmissionpayment)
- [NewFormSubmissionWorkflowEvent](../wiki/SubmissionTypes#newformsubmissionworkflowevent)
- [S3SubmissionData](../wiki/SubmissionTypes#s3submissiondata)
- [S3SubmissionDataDevice](../wiki/SubmissionTypes#s3submissiondatadevice)
- [S3SubmissionDataDeviceBrowser](../wiki/SubmissionTypes#s3submissiondatadevicebrowser)
- [S3SubmissionDataDeviceCordova](../wiki/SubmissionTypes#s3submissiondatadevicecordova)
- [WestpacQuickWebPayment](../wiki/SubmissionTypes#westpacquickwebpayment)
- [\_BaseFormStoreRecord](../wiki/SubmissionTypes#_baseformstorerecord)
- [\_FormSubmissionMeta](../wiki/SubmissionTypes#_formsubmissionmeta)

## Type Aliases

### BPOINTPayment

Ƭ **BPOINTPayment**: [`BaseFormSubmissionPayment`](../wiki/SubmissionTypes#baseformsubmissionpayment) & { `paymentTransaction?`: { `Action`: `string` ; `Amount`: `number` ; `AmountOriginal`: `number` ; `AmountSurcharge`: `number` ; `AuthoriseId`: `string` ; `BankAccountDetails`: { `AccountName`: `string` ; `BSBNumber`: `string` ; `TruncatedAccountNumber`: `string`  } ; `BankResponseCode`: `string` ; `BillerCode`: `string` ; `CVNResult`: { `CVNResultCode`: ``"M"`` \| ``"S"`` \| ``"P"`` \| ``"U"`` \| ``"N"`` \| ``"Unsupported"``  } ; `CardDetails`: { `CardHolderName`: `string` ; `Category`: `string` ; `ExpiryDate`: `string` ; `Issuer`: `string` ; `IssuerCountryCode`: `string` ; `Localisation`: `string` ; `MaskedCardNumber`: `string` ; `SubType`: ``"debit"`` \| ``"credit"`` \| ``"charge"`` \| ``"unknown"``  } ; `CardType`: ``"AX"`` \| ``"DC"`` \| ``"JC"`` \| ``"MC"`` \| ``"UP"`` \| ``"VC"`` ; `Crn1`: `string` ; `Crn2`: `string` ; `Crn3`: `string` ; `Currency`: `string` ; `DVToken`: `string` ; `EmailAddress`: `string` ; `FraudScreeningResponse`: { `ReDResponse`: { `FRAUD_NEURAL`: `string` ; `FRAUD_REC_ID`: `string` ; `FRAUD_RFC`: `string` ; `FRAUD_RSP_CD`: `string` ; `FRAUD_STAT_CD`: `string` ; `ORD_ID`: `string` ; `REQ_ID`: `string` ; `STAT_CD`: `string`  } ; `ResponseCode`: `string` ; `ResponseMessage`: `string` ; `TxnRejected`: `boolean`  } ; `IsCVNPresent`: `boolean` ; `IsTestTxn`: `boolean` ; `IsThreeDS`: `boolean` ; `MerchantNumber`: `string` ; `MerchantReference`: `string` ; `OriginalTxnNumber`: `string` ; `ProcessedDateTime`: `string` ; `RRN`: `string` ; `ReceiptNumber`: `string` ; `ResponseCode`: `string` ; `ResponseText`: `string` ; `SettlementDate`: `string` ; `Source`: ``"api"`` \| ``"callcentre"`` \| ``"customerportal"`` \| ``"internet"`` \| ``"invoiceportal"`` \| ``"ishop"`` \| ``"ivr"`` \| ``"backoffice"`` \| ``"mobilebackoffice"`` \| ``"sftp"`` \| ``"unknown"`` ; `StatementDescriptor`: { `AddressLine1?`: `string` ; `AddressLine2?`: `string` ; `City?`: `string` ; `CompanyName?`: `string` ; `CountryCode?`: `string` ; `MerchantName?`: `string` ; `PhoneNumber?`: `string` ; `PostCode?`: `string` ; `State?`: `string`  } ; `StoreCard`: `boolean` ; `SubType`: ``"single"`` \| ``"recurring"`` ; `ThreeDSResponse`: { `Eci`: `string` ; `Enrolled`: `string` ; `Status`: `string` ; `VerifySecurityLevel`: `string` ; `VerifyStatus`: `string` ; `VerifyToken`: `string` ; `VerifyType`: `string` ; `Xid`: `string`  } ; `TxnNumber`: `string` ; `Type`: ``"callcenter"`` \| ``"cardpresent"`` \| ``"ecommerce"`` \| ``"internet"`` \| ``"ivr"`` \| ``"mailorder"`` \| ``"telephoneorder"``  } ; `type`: [`BPOINTSubmissionEvent`](../wiki/SubmissionEventTypes#bpointsubmissionevent)[``"type"``]  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:275

___

### BaseFormSubmissionPayment

Ƭ **BaseFormSubmissionPayment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formId` | `number` |
| `id` | `string` |
| `status` | ``"PENDING"`` \| ``"SUCCEEDED"`` \| ``"FAILED"`` |
| `submissionId` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:233

___

### CPPayPayment

Ƭ **CPPayPayment**: [`BaseFormSubmissionPayment`](../wiki/SubmissionTypes#baseformsubmissionpayment) & { `paymentTransaction?`: { `cpPayVersion?`: ``"v1"``  } & `Required`<`cpPayV1Components`[``"schemas"``][``"ValidateTransactionResultDto"``]\> \| { `cpPayVersion`: ``"v2"``  } & `Required`<`cpPayV2Components`[``"schemas"``][``"TransactionDetailsViewModelResponseEnvelope"``]\> ; `type`: [`CPPaySubmissionEvent`](../wiki/SubmissionEventTypes#cppaysubmissionevent)[``"type"``]  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:240

___

### DbFormStoreRecord

Ƭ **DbFormStoreRecord**: [`_BaseFormStoreRecord`](../wiki/SubmissionTypes#_baseformstorerecord) & { `createdAt`: `Date` ; `dateTimeSubmitted`: `Date`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:217

___

### FormStoreDefinition

Ƭ **FormStoreDefinition**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formElements` | [`FormElementWithName`](../wiki/FormTypes#formelementwithname)[] |
| `formId` | `number` |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:228

___

### FormStoreRecord

Ƭ **FormStoreRecord**: [`_BaseFormStoreRecord`](../wiki/SubmissionTypes#_baseformstorerecord) & { `createdAt`: `string` ; `dateTimeSubmitted`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:223

___

### FormSubmissionAttachment

Ƭ **FormSubmissionAttachment**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `contentType` | `string` |
| `fileName` | `string` |
| `id` | `string` |
| `isPrivate` | `boolean` |
| `s3` | { `bucket`: `string` ; `key`: `string` ; `region`: `string`  } |
| `s3.bucket` | `string` |
| `s3.key` | `string` |
| `s3.region` | `string` |
| `uploadedAt?` | `string` |
| `url` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:189

___

### FormSubmissionFileAccessToken

Ƭ **FormSubmissionFileAccessToken**: { `createdAt`: `string` ; `id`: `string`  } & [`NewFormSubmissionFileAccessToken`](../wiki/SubmissionTypes#newformsubmissionfileaccesstoken)

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:184

___

### FormSubmissionMeta

Ƭ **FormSubmissionMeta**: [`_FormSubmissionMeta`](../wiki/SubmissionTypes#_formsubmissionmeta) & { `key?`: { `id`: `string` ; `name`: `string`  }  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:118

___

### FormSubmissionPayment

Ƭ **FormSubmissionPayment**: [`NewFormSubmissionPayment`](../wiki/SubmissionTypes#newformsubmissionpayment) & { `createdAt`: `string` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:389

___

### FormSubmissionWorkflowEvent

Ƭ **FormSubmissionWorkflowEvent**: [`NewFormSubmissionWorkflowEvent`](../wiki/SubmissionTypes#newformsubmissionworkflowevent) & { `createdAt`: `string` ; `id`: `number`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:412

___

### FormsAppDraft

Ƭ **FormsAppDraft**: [`NewFormsAppDraft`](../wiki/SubmissionTypes.NewFormsAppDraft) & { `createdAt?`: `string` ; `draftDataId?`: `string` ; `draftId`: `string` ; `updatedAt?`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:30

___

### FormsAppJob

Ƭ **FormsAppJob**: [`NewFormsAppJob`](../wiki/SubmissionTypes.NewFormsAppJob) & { `createdAt`: `string` ; `id`: `string` ; `isSubmitted`: `boolean` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:66

___

### NewDbFormStoreRecord

Ƭ **NewDbFormStoreRecord**: `Omit`<[`DbFormStoreRecord`](../wiki/SubmissionTypes#dbformstorerecord), ``"_id"``\>

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:221

___

### NewFormSubmissionFileAccessToken

Ƭ **NewFormSubmissionFileAccessToken**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `s3` | [`S3ObjectCredentials`](../wiki/AWSTypes#s3objectcredentials)[``"s3"``] |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:180

___

### NewFormSubmissionMeta

Ƭ **NewFormSubmissionMeta**: [`_FormSubmissionMeta`](../wiki/SubmissionTypes#_formsubmissionmeta) & { `keyId?`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:113

___

### NewFormSubmissionPayment

Ƭ **NewFormSubmissionPayment**: [`CPPayPayment`](../wiki/SubmissionTypes#cppaypayment) \| [`WestpacQuickWebPayment`](../wiki/SubmissionTypes#westpacquickwebpayment) \| [`BPOINTPayment`](../wiki/SubmissionTypes#bpointpayment)

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:384

___

### NewFormSubmissionWorkflowEvent

Ƭ **NewFormSubmissionWorkflowEvent**: { `error?`: `string` ; `event`: [`FormWorkflowEvent`](../wiki/SubmissionEventTypes#formworkflowevent) \| [`FormSchedulingEvent`](../wiki/SubmissionEventTypes#formschedulingevent) ; `finishedAt?`: `string` ; `formId`: `number` ; `startedAt?`: `string` ; `status`: ``"QUEUED"`` \| ``"STARTED"`` \| ``"FAILED"`` \| ``"SUCCEEDED"``  } & { `stage`: ``"SCHEDULING"`` \| ``"SUBMISSION"`` \| ``"APPROVAL"`` \| ``"REPLAY"`` ; `submissionId`: `string`  } \| { `draftId`: `string` ; `stage`: ``"DRAFT"``  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:394

___

### S3SubmissionData

Ƭ **S3SubmissionData**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `definition` | [`Form`](../wiki/FormTypes#form) |
| `device?` | [`S3SubmissionDataDevice`](../wiki/SubmissionTypes#s3submissiondatadevice) |
| `externalId?` | `string` |
| `formsAppId` | `number` |
| `ipAddress?` | `string` |
| `keyId?` | `string` |
| `lastElementUpdated?` | [`FormElement`](../wiki/FormTypes#formelement) |
| `submission` | { `[name: string]`: `unknown`;  } |
| `submissionTimestamp` | `string` |
| `user?` | [`_FormSubmissionMeta`](../wiki/SubmissionTypes#_formsubmissionmeta)[``"user"``] |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:165

___

### S3SubmissionDataDevice

Ƭ **S3SubmissionDataDevice**: [`S3SubmissionDataDeviceCordova`](../wiki/SubmissionTypes#s3submissiondatadevicecordova) \| [`S3SubmissionDataDeviceBrowser`](../wiki/SubmissionTypes#s3submissiondatadevicebrowser)

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:161

___

### S3SubmissionDataDeviceBrowser

Ƭ **S3SubmissionDataDeviceBrowser**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `appCodeName` | typeof `window.navigator.appCodeName` |
| `appName` | typeof `window.navigator.appName` |
| `appVersion` | typeof `window.navigator.appVersion` |
| `cookieEnabled` | typeof `window.navigator.cookieEnabled` |
| `hardwareConcurrency` | typeof `window.navigator.hardwareConcurrency` |
| `language` | typeof `window.navigator.language` |
| `maxTouchPoints` | typeof `window.navigator.maxTouchPoints` |
| `platform` | typeof `window.navigator.platform` |
| `type` | ``"PWA"`` \| ``"BROWSER"`` |
| `userAgent` | typeof `window.navigator.userAgent` |
| `vendor` | typeof `window.navigator.vendor` |
| `vendorSub` | typeof `window.navigator.vendorSub` |
| `webdriver` | typeof `window.navigator.webdriver` |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:146

___

### S3SubmissionDataDeviceCordova

Ƭ **S3SubmissionDataDeviceCordova**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cordova?` | `boolean` |
| `isVirtual?` | `boolean` |
| `manufacturer?` | `string` |
| `model?` | `string` |
| `platform?` | `string` |
| `serial?` | `string` |
| `type` | ``"CORDOVA"`` |
| `uuid?` | `string` |
| `version?` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:135

___

### WestpacQuickWebPayment

Ƭ **WestpacQuickWebPayment**: [`BaseFormSubmissionPayment`](../wiki/SubmissionTypes#baseformsubmissionpayment) & { `paymentTransaction?`: { `cardScheme?`: `string` ; `communityCode?`: `string` ; `createdDateTime?`: `string` ; `customerReferenceNumber?`: `string` ; `paymentAmount?`: `string` ; `paymentReference`: `string` ; `receiptNumber?`: `string` ; `responseCode?`: `string` ; `responseDescription?`: `string` ; `settlementDate?`: `string` ; `sourceCode?`: `string` ; `successFlag`: `string` ; `supplierBusinessCode?`: `string` ; `surchargeAmount?`: `string`  } ; `type`: [`WestpacQuickWebSubmissionEvent`](../wiki/SubmissionEventTypes#westpacquickwebsubmissionevent)[``"type"``]  }

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:255

___

### \_BaseFormStoreRecord

Ƭ **\_BaseFormStoreRecord**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `_id` | `string` |
| `definition` | [`Form`](../wiki/FormTypes#form) |
| `device?` | [`S3SubmissionDataDevice`](../wiki/SubmissionTypes#s3submissiondatadevice) |
| `externalId?` | `string` |
| `formsAppId` | `number` |
| `ipAddress?` | `string` |
| `jobId?` | `string` |
| `key?` | [`FormSubmissionMeta`](../wiki/SubmissionTypes#formsubmissionmeta)[``"key"``] |
| `submission` | [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``] |
| `submissionId` | `string` |
| `user?` | [`UserProfile`](../wiki/MiscTypes.UserProfile) |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:203

___

### \_FormSubmissionMeta

Ƭ **\_FormSubmissionMeta**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `createdAt` | `string` | The date and time (in ISO format) the record was created. |
| `dateTimeSubmitted?` | `string` | The date and time (in ISO format) the form was submitted. If this is undefiend, then the submission data has not yet been submitted |
| `externalId?` | `string` | - |
| `formId` | `number` | The id of the OneBlink Form |
| `formName?` | `string` | - |
| `formsAppId` | `number` | The id of the Forms App submitting for |
| `jobId?` | `string` | - |
| `submissionId` | `string` | The id of the submission data |
| `user?` | [`UserProfile`](../wiki/MiscTypes.UserProfile) | Information about the user that submitted the form |
| `validationResult?` | { `error`: `string` ; `isInvalid`: ``true``  } \| { `isInvalid`: ``false``  } | - |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:87
