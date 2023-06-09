# Interface: NewFormsAppDraft

[SubmissionTypes](../wiki/SubmissionTypes).NewFormsAppDraft

## Table of contents

### Properties

- [externalId](../wiki/SubmissionTypes.NewFormsAppDraft#externalid)
- [formId](../wiki/SubmissionTypes.NewFormsAppDraft#formid)
- [jobId](../wiki/SubmissionTypes.NewFormsAppDraft#jobid)
- [previousFormSubmissionApprovalId](../wiki/SubmissionTypes.NewFormsAppDraft#previousformsubmissionapprovalid)
- [title](../wiki/SubmissionTypes.NewFormsAppDraft#title)

## Properties

### externalId

• **externalId**: `string` \| [`NoU`](../wiki/MiscTypes#nou)

The external id provided by a developer

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:20

___

### formId

• **formId**: `number`

The id of the form the draft was saved against

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:18

___

### jobId

• **jobId**: `string` \| [`NoU`](../wiki/MiscTypes#nou)

The id of the job associated with the draft

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:22

___

### previousFormSubmissionApprovalId

• `Optional` **previousFormSubmissionApprovalId**: `string`

The previous form submission approval id, if the draft is a response to a
clarification request on the submission approval

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:27

___

### title

• **title**: `string`

The title input by the user to display the draft

#### Defined in

node_modules/@oneblink/types/typescript/submissions.d.ts:16
