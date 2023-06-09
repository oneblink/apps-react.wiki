# Interface: NewFormsAppJob

[SubmissionTypes](../wiki/SubmissionTypes).NewFormsAppJob

## Table of contents

### Properties

- [details](../wiki/SubmissionTypes.NewFormsAppJob#details)
- [draft](../wiki/SubmissionTypes.NewFormsAppJob#draft)
- [externalId](../wiki/SubmissionTypes.NewFormsAppJob#externalid)
- [formId](../wiki/SubmissionTypes.NewFormsAppJob#formid)
- [preFillFormDataId](../wiki/SubmissionTypes.NewFormsAppJob#prefillformdataid)
- [username](../wiki/SubmissionTypes.NewFormsAppJob#username)

## Properties

### details

• **details**: `Object`

The job details

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description?` | `string` | The job description |
| `key?` | `string` | The job key |
| `priority?` | `number` | The job priority |
| `title` | `string` | The job title |
| `type?` | `string` | The job type |

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:52

___

### draft

• `Optional` **draft**: [`FormsAppDraft`](../wiki/SubmissionTypes#formsappdraft)

If the job was started and saved as a draft, this will include the draft.

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:46

___

### externalId

• `Optional` **externalId**: `string`

The external id set when the job was created

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:48

___

### formId

• **formId**: `number`

The id of the form associated with the job

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:44

___

### preFillFormDataId

• `Optional` **preFillFormDataId**: `string`

The id of the prefill data associated with the job

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:50

___

### username

• **username**: `string`

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:42
