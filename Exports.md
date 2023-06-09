# @oneblink/apps-react

## Table of contents

### Namespaces

- [APITypes](../wiki/APITypes)
- [AWSTypes](../wiki/AWSTypes)
- [ApprovalTypes](../wiki/ApprovalTypes)
- [CDNTypes](../wiki/CDNTypes)
- [CivicaTypes](../wiki/CivicaTypes)
- [ConditionTypes](../wiki/ConditionTypes)
- [EmailTemplateTypes](../wiki/EmailTemplateTypes)
- [EnvironmentTypes](../wiki/EnvironmentTypes)
- [FormTypes](../wiki/FormTypes)
- [FormsAppsTypes](../wiki/FormsAppsTypes)
- [FreshdeskTypes](../wiki/FreshdeskTypes)
- [GeoscapeTypes](../wiki/GeoscapeTypes)
- [IntegrationTypes](../wiki/IntegrationTypes)
- [KeyTypes](../wiki/KeyTypes)
- [MiscTypes](../wiki/MiscTypes)
- [OrganisationTypes](../wiki/OrganisationTypes)
- [PDFTypes](../wiki/PDFTypes)
- [PointTypes](../wiki/PointTypes)
- [SchedulingTypes](../wiki/SchedulingTypes)
- [SubmissionEventTypes](../wiki/SubmissionEventTypes)
- [SubmissionTypes](../wiki/SubmissionTypes)
- [TeamMemberTypes](../wiki/TeamMemberTypes)

### Type Aliases

- [AuthContextValue](../wiki/Exports#authcontextvalue)
- [DraftsContextValue](../wiki/Exports#draftscontextvalue)
- [FormElementConditionallyShown](../wiki/Exports#formelementconditionallyshown)
- [FormElementConditionallyShownElement](../wiki/Exports#formelementconditionallyshownelement)
- [FormElementKey](../wiki/Exports#formelementkey)
- [FormElementLookupHandler](../wiki/Exports#formelementlookuphandler)
- [FormElementValidation](../wiki/Exports#formelementvalidation)
- [FormElementValueChangeHandler](../wiki/Exports#formelementvaluechangehandler)
- [FormElementsConditionallyShown](../wiki/Exports#formelementsconditionallyshown)
- [FormElementsValidation](../wiki/Exports#formelementsvalidation)
- [IsDirtyProps](../wiki/Exports#isdirtyprops)
- [LoadDataState](../wiki/Exports#loaddatastate)
- [OneBlinkFormBaseProps](../wiki/Exports#oneblinkformbaseprops)
- [OneBlinkFormControlledProps](../wiki/Exports#oneblinkformcontrolledprops)
- [PendingSubmissionsContextValue](../wiki/Exports#pendingsubmissionscontextvalue)
- [RepeatableSetEntryIndex](../wiki/Exports#repeatablesetentryindex)
- [SetFormSubmission](../wiki/Exports#setformsubmission)

### Functions

- [AuthContextProvider](../wiki/Exports#authcontextprovider)
- [DraftsContextProvider](../wiki/Exports#draftscontextprovider)
- [MuiV4CompatibleDatePicker](../wiki/Exports#muiv4compatibledatepicker)
- [MuiV4CompatibleDateTimePicker](../wiki/Exports#muiv4compatibledatetimepicker)
- [MuiV4CompatibleTimePicker](../wiki/Exports#muiv4compatibletimepicker)
- [OneBlinkAutoSaveForm](../wiki/Exports#oneblinkautosaveform)
- [OneBlinkForm](../wiki/Exports#oneblinkform)
- [OneBlinkFormControlled](../wiki/Exports#oneblinkformcontrolled)
- [OneBlinkFormStoreClearFiltersButton](../wiki/Exports#oneblinkformstoreclearfiltersbutton)
- [OneBlinkFormStoreColumnsButton](../wiki/Exports#oneblinkformstorecolumnsbutton)
- [OneBlinkFormStoreDownloadButton](../wiki/Exports#oneblinkformstoredownloadbutton)
- [OneBlinkFormStoreProvider](../wiki/Exports#oneblinkformstoreprovider)
- [OneBlinkFormStoreRefreshButton](../wiki/Exports#oneblinkformstorerefreshbutton)
- [OneBlinkFormStoreTable](../wiki/Exports#oneblinkformstoretable)
- [OneBlinkReadOnlyForm](../wiki/Exports#oneblinkreadonlyform)
- [PaymentReceipt](../wiki/Exports#paymentreceipt)
- [ProgressBar](../wiki/Exports#progressbar)
- [useAuth](../wiki/Exports#useauth)
- [useBooleanState](../wiki/Exports#usebooleanstate)
- [useClickOutsideElement](../wiki/Exports#useclickoutsideelement)
- [useDrafts](../wiki/Exports#usedrafts)
- [useFormSubmissionAutoSaveState](../wiki/Exports#useformsubmissionautosavestate)
- [useFormSubmissionState](../wiki/Exports#useformsubmissionstate)
- [useIsMounted](../wiki/Exports#useismounted)
- [useIsOffline](../wiki/Exports#useisoffline)
- [useLoadDataState](../wiki/Exports#useloaddatastate)
- [useLogin](../wiki/Exports#uselogin)
- [useNullableState](../wiki/Exports#usenullablestate)
- [useSignUp](../wiki/Exports#usesignup)

### Components

- [IsOfflineContextProvider](../wiki/Exports#isofflinecontextprovider)
- [PendingSubmissionsContextProvider](../wiki/Exports#pendingsubmissionscontextprovider)

### Hooks

- [usePendingSubmissions](../wiki/Exports#usependingsubmissions)

## Type Aliases

### AuthContextValue

Ƭ **AuthContextValue**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `isLoggedIn` | `boolean` | `true` if the current user is logged in |
| `isUsingFormsKey` | `boolean` | `true` if [`<AuthContextProvider />`](#AuthContextProvider) was passed the `formsKeyToken` prop |
| `userFriendlyName` | `string` \| `undefined` | See [auth-service.getUserFriendlyName()](https://oneblink.github.io/apps/modules/authService.html#getUserFriendlyName) |
| `userProfile` | [`UserProfile`](../wiki/MiscTypes.UserProfile) \| ``null`` | See [auth-service.getUserProfile()](https://oneblink.github.io/apps/modules/authService.html#getUserProfile) |

#### Defined in

[src/hooks/useAuth.tsx:5](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useAuth.tsx#L5)

___

### DraftsContextValue

Ƭ **DraftsContextValue**: `Object`

The value returned from `useDrafts()` hook

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `clearLoadError` | () => `void` | A function to clear Error object from loading drafts |
| `clearSyncError` | () => `void` | A function to clear Error object from syncing drafts |
| `deleteDraft` | (`draftId`: `string`) => `Promise`<`void`\> | A function to remove a draft |
| `drafts` | [`FormsAppDraft`](../wiki/SubmissionTypes#formsappdraft)[] | The incomplete submissions that were saved for later |
| `isLoading` | `boolean` | `true` drafts are currently loading. |
| `isSyncing` | `boolean` | `true` drafts are syncing with other devices |
| `loadError` | `Error` \| ``null`` | An Error object if loading drafts fails |
| `reloadDrafts` | () => `unknown` | A function to trigger loading of the drafts |
| `syncDrafts` | () => `unknown` | A function to trigger syncing of the drafts |
| `syncError` | `Error` \| ``null`` | An Error object if syncing drafts fails |

#### Defined in

[src/hooks/useDrafts.tsx:9](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useDrafts.tsx#L9)

___

### FormElementConditionallyShown

Ƭ **FormElementConditionallyShown**: `undefined` \| [`FormElementConditionallyShownElement`](../wiki/Exports#formelementconditionallyshownelement) \| { `formElements`: [`FormElementsConditionallyShown`](../wiki/Exports#formelementsconditionallyshown) \| `undefined` ; `isHidden`: `boolean` ; `type`: ``"formElements"``  } \| { `entries`: `Record`<`string`, [`FormElementsConditionallyShown`](../wiki/Exports#formelementsconditionallyshown) \| `undefined`\> ; `isHidden`: `boolean` ; `type`: ``"repeatableSet"``  }

#### Defined in

node_modules/@oneblink/sdk-core/dist/conditionalLogicService/generateFormElementsConditionallyShown.d.ts:9

___

### FormElementConditionallyShownElement

Ƭ **FormElementConditionallyShownElement**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `dependencyIsLoading?` | `boolean` |
| `isHidden` | `boolean` |
| `options?` | [`ChoiceElementOption`](../wiki/FormTypes#choiceelementoption)[] |
| `type` | ``"formElement"`` |

#### Defined in

node_modules/@oneblink/sdk-core/dist/conditionalLogicService/generateFormElementsConditionallyShown.d.ts:3

___

### FormElementKey

Ƭ **FormElementKey**: `string`

#### Defined in

[src/types/form.ts:9](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L9)

___

### FormElementLookupHandler

Ƭ **FormElementLookupHandler**: (`setter`: (`data`: { `elements`: [`FormElement`](../wiki/FormTypes#formelement)[] ; `lastElementUpdated`: [`FormElement`](../wiki/FormTypes#formelement) \| `undefined` ; `submission`: [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``]  }) => { `elements`: [`FormElement`](../wiki/FormTypes#formelement)[] ; `submission`: [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``]  }) => `void`

#### Type declaration

▸ (`setter`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `setter` | (`data`: { `elements`: [`FormElement`](../wiki/FormTypes#formelement)[] ; `lastElementUpdated`: [`FormElement`](../wiki/FormTypes#formelement) \| `undefined` ; `submission`: [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``]  }) => { `elements`: [`FormElement`](../wiki/FormTypes#formelement)[] ; `submission`: [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``]  } |

##### Returns

`void`

#### Defined in

[src/types/form.ts:38](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L38)

___

### FormElementValidation

Ƭ **FormElementValidation**: `undefined` \| `string` \| { `formElements`: [`FormElementsValidation`](../wiki/Exports#formelementsvalidation) \| `undefined` ; `type`: ``"formElements"``  } \| { `entries`: `Record`<[`RepeatableSetEntryIndex`](../wiki/Exports#repeatablesetentryindex), [`FormElementsValidation`](../wiki/Exports#formelementsvalidation) \| `undefined`\> ; `set`: `string` \| `undefined` ; `type`: ``"repeatableSet"``  }

#### Defined in

[src/types/form.ts:17](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L17)

___

### FormElementValueChangeHandler

Ƭ **FormElementValueChangeHandler**<`T`\>: (`element`: [`FormElement`](../wiki/FormTypes#formelement), `value?`: `T` \| (`existingValue?`: `T`) => `T` \| `undefined`) => `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Type declaration

▸ (`element`, `value?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`FormElement`](../wiki/FormTypes#formelement) |
| `value?` | `T` \| (`existingValue?`: `T`) => `T` \| `undefined` |

##### Returns

`void`

#### Defined in

[src/types/form.ts:33](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L33)

___

### FormElementsConditionallyShown

Ƭ **FormElementsConditionallyShown**: `Record`<`string`, [`FormElementConditionallyShown`](../wiki/Exports#formelementconditionallyshown)\>

#### Defined in

node_modules/@oneblink/sdk-core/dist/conditionalLogicService/generateFormElementsConditionallyShown.d.ts:2

___

### FormElementsValidation

Ƭ **FormElementsValidation**: `Record`<[`FormElementKey`](../wiki/Exports#formelementkey), [`FormElementValidation`](../wiki/Exports#formelementvalidation)\>

#### Defined in

[src/types/form.ts:12](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L12)

___

### IsDirtyProps

Ƭ **IsDirtyProps**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `isDirty` | `boolean` |
| `setIsDirty` | () => `void` |

#### Defined in

[src/types/form.ts:57](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L57)

___

### LoadDataState

Ƭ **LoadDataState**<`T`\>: { `result`: `T` ; `status`: ``"SUCCESS"``  } \| { `error`: `Error` ; `status`: ``"ERROR"``  } \| { `status`: ``"LOADING"``  }

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[src/hooks/useLoadDataState.ts:4](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useLoadDataState.ts#L4)

___

### OneBlinkFormBaseProps

Ƭ **OneBlinkFormBaseProps**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `abnLookupAuthenticationGuid?` | `string` | An [ABN Lookup Authentication Guid](https://abr.business.gov.au/Tools/WebServices). Required if the form contains a `abn` form element. |
| `attachmentRetentionInDays?` | `number` | Number of days attachments are retained for. |
| `buttons?` | [`FormsListStyles`](../wiki/FormsAppsTypes#formsliststyles)[``"buttons"``] | Change properties for certain buttons on the form. |
| `captchaSiteKey?` | `string` | A [reCAPTCHA Site Key](https://developers.google.com/recaptcha/intro). Required if the form contains a `captcha` form element. |
| `disabled?` | `boolean` | Whether the form is currently able to be submitted. False by default. |
| `googleMapsApiKey?` | `string` | A [Google Maps API Key](https://developers.google.com/maps/documentation/javascript/get-api-key). Required if the form contains a `location` form element. |
| `handleNavigateAway?` | () => `unknown` | The function to call when the user needs to navigate away from the form. e.g. `history.push` |
| `isInfoPage?` | ``"YES"`` \| ``"NO"`` \| ``"CALCULATED"`` | Determines whether the form is submittable or not. Info page type forms show a "Done" button instead of a "Submit" button. Defaults to "CALCULATED" |
| `isPendingQueueEnabled` | `boolean` | If set to `false`, submission will be prevented while offline. If set to `true`, the user will be prompted to allow them to continue with attachments uploading in the background later. |
| `isPreview?` | `boolean` | - |
| `onCancel` | () => `unknown` | The function to call when the user cancels the form |
| `onSaveDraft?` | (`newDraftSubmission`: `submissionService.NewDraftSubmission`) => `unknown` | The function to call when the user wishes to save there submission data as a draft submission. If not specified, drafts cannot be saved. See [NewDraftSubmission](https://oneblink.github.io/apps/modules/submissionService.html#NewDraftSubmission) for the structure of the argument. |
| `onSubmit` | (`newFormSubmission`: `submissionService.NewFormSubmission`) => `unknown` | The function to call when the user submits the form with valid submission data. See [NewFormSubmission](https://oneblink.github.io/apps/modules/submissionService.html#NewFormSubmission) for the structure of the argument. |
| `primaryColour?` | `string` | Hex colour value for certain inputs (defaults to `#4c8da7`). |

#### Defined in

[src/OneBlinkFormBase.tsx:45](https://github.com/oneblink/apps-react/blob/0d7177e/src/OneBlinkFormBase.tsx#L45)

___

### OneBlinkFormControlledProps

Ƭ **OneBlinkFormControlledProps**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `definition` | [`Form`](../wiki/FormTypes#form) |
| `lastElementUpdated?` | [`FormElement`](../wiki/FormTypes#formelement) |
| `setFormSubmission` | [`SetFormSubmission`](../wiki/Exports#setformsubmission) |
| `submission` | [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``] |

#### Defined in

[src/OneBlinkFormBase.tsx:109](https://github.com/oneblink/apps-react/blob/0d7177e/src/OneBlinkFormBase.tsx#L109)

___

### PendingSubmissionsContextValue

Ƭ **PendingSubmissionsContextValue**: `Object`

The value returned from `usePendingSubmissions()` hook

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `deletePendingSubmission` | (`pendingTimestamp`: `string`) => `unknown` | A function to remove a submission from the pending submissions |
| `hideFailedNotification` | () => `unknown` | A function to hide the notification when a submission fails to process |
| `isLoading` | `boolean` | `true` if the pending submissions are currently loading |
| `isProcessingPendingQueue` | `boolean` | `true` submissions that where submitted offline are being processed |
| `isShowingFailedNotification` | `boolean` | `true` if a submission being processed fails |
| `isShowingSuccessNotification` | `boolean` | `true` if a submission being processed completes successfully. |
| `loadError` | `Error` \| ``null`` | An Error object if loading pending submissions fails |
| `pendingSubmissions` | `submissionService.PendingFormSubmission`[] | The submissions that were submitted offline and can be processed when back online |
| `processPendingQueue` | () => `unknown` | A function to trigger processing of the pending queue |
| `reloadPendingSubmissions` | () => `unknown` | A function to trigger loading of the submissions that were submitted offline |

#### Defined in

[src/hooks/usePendingSubmissions.tsx:8](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/usePendingSubmissions.tsx#L8)

___

### RepeatableSetEntryIndex

Ƭ **RepeatableSetEntryIndex**: `string`

#### Defined in

[src/types/form.ts:10](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L10)

___

### SetFormSubmission

Ƭ **SetFormSubmission**: `React.Dispatch`<`React.SetStateAction`<{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: [`FormElement`](../wiki/FormTypes#formelement) \| `undefined` ; `submission`: [`S3SubmissionData`](../wiki/SubmissionTypes#s3submissiondata)[``"submission"``]  }\>\>

#### Defined in

[src/types/form.ts:49](https://github.com/oneblink/apps-react/blob/0d7177e/src/types/form.ts#L49)

## Functions

### AuthContextProvider

▸ **AuthContextProvider**(`props`): `Element`

`<AuthContextProvider />` is a React Component that provides the context for
the `useAuth()` hook to be used by components further down your component
tree. **It should only be included in your component tree once and ideally at
the root of the application.**

#### Example

```jsx
import * as React from 'react'
import { AuthContextProvider } from '@oneblink/apps-react'

function Component() {
  const auth = useAuth()
  // use auth here
}

function App() {
  return (
    <AuthContextProvider>
      <Component />
    </AuthContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `props` | `Object` |  |
| `props.children` | `ReactNode` | Your application components |
| `props.formsKeyToken?` | `string` | A Forms Key token being used to make requests to the OneBlink API on behalf of the user |
| `props.userToken?` | `string` | An encrypted user token that will be used included in the submission on behalf of the user |

#### Returns

`Element`

#### Defined in

[src/hooks/useAuth.tsx:65](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useAuth.tsx#L65)

___

### DraftsContextProvider

▸ **DraftsContextProvider**(`props`): `Element`

React Component that provides the context for the `useDrafts()` hook to be
used by components further down your component tree. **It should only be
included in your component tree once and ideally at the root of the
application.**

#### Example

```jsx
import * as React from 'react'
import { DraftsContextProvider } from '@oneblink/apps-react'

function Component() {
  const draftsContext = useDrafts()
  // use drafts here
}

function App() {
  return (
    <DraftsContextProvider>
      <Component />
    </DraftsContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children` | `ReactNode` |
| `props.formsAppId` | `number` |
| `props.isDraftsEnabled` | `boolean` |

#### Returns

`Element`

#### Defined in

[src/hooks/useDrafts.tsx:81](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useDrafts.tsx#L81)

___

### MuiV4CompatibleDatePicker

▸ **MuiV4CompatibleDatePicker**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Props` |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### MuiV4CompatibleDateTimePicker

▸ **MuiV4CompatibleDateTimePicker**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Props` |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### MuiV4CompatibleTimePicker

▸ **MuiV4CompatibleTimePicker**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Props` |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkAutoSaveForm

▸ **OneBlinkAutoSaveForm**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

This component is a drop in replacement for [OneBlinkForm](../wiki/Exports#oneblinkform) with the
addition of auto save happening periodically to prevent users from losing
submission data.

If you need auto saving with a controlled form, see the
[OneBlinkFormControlled](../wiki/Exports#oneblinkformcontrolled) component for a full example.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`OneBlinkFormBaseProps`](../wiki/Exports#oneblinkformbaseprops) & { `form`: [`Form`](../wiki/FormTypes#form) ; `initialSubmission?`: { `[name: string]`: `unknown`;  } ; `resumeAtElement?`: [`FormElement`](../wiki/FormTypes#formelement)  } & { `autoSaveKey`: `string` ; `removeAutoSaveDataBeforeSaveDraft?`: `boolean` ; `removeAutoSaveDataBeforeSubmit?`: `boolean`  } |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkForm

▸ **OneBlinkForm**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

Component for rendering a OneBlink Form. This component will render the
submit, cancel and save draft buttons but it is up to the developer to
implement what happens when those buttons are clicked.

It is also recommended to import the `css` from this library as well.

```js
import { OneBlinkForm } from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'
```

#### Example

```tsx
import React from 'react'
import ReactDOM from 'react-dom'
import { FormTypes } from '@oneblink/types'
import {
  OneBlinkAppsError,
  draftService,
  submissionService,
} from '@oneblink/apps'
import {
  IsOfflineContextProvider,
  OneBlinkForm,
  useIsMounted,
} from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'

const captchaSiteKey = 'ENTER_YOUR_SITE_KEY_HERE'
const googleMapsApiKey = 'ENTER_YOUR_MAPS_API_KEY_HERE'
const formsAppId = 1
const form: FormTypes.Form = {
  id: 1,
  name: 'Name of Form',
  description: '',
  organisationId: 'abc123',
  formsAppEnvironmentId: 1,
  formsAppIds: [],
  elements: [],
  isAuthenticated: false,
  isMultiPage: false,
  isInfoPage: false,
  publishStartDate: null,
  publishEndDate: null,
  postSubmissionAction: 'FORMS_LIBRARY',
  submissionEvents: [],
  tags: [],
}

function FormContainer() {
  const isMounted = useIsMounted()

  const [{ isSavingDraft, saveDraftError }, setSaveDraftState] =
    React.useState({
      isSavingDraft: false,
      saveDraftError: null,
    })

  const [
    { isSubmitting, submitError, formSubmissionResult },
    setSubmitState,
  ] = React.useState({
    formSubmissionResult: null,
    isSubmitting: false,
    submitError: null,
  })

  const handleSubmit = React.useCallback(
    async (newFormSubmission: FormTypes.NewFormSubmission) => {
      const formSubmission: FormSubmission = Object.assign(
        {},
        newFormSubmission,
        {
          formsAppId,
          jobId: null,
          externalId: null,
          draftId: null,
          preFillFormDataId: null,
        },
      )

      setSubmitState({
        formSubmissionResult: null,
        submitError: null,
        isSubmitting: true,
      })

      try {
        const newFormSubmissionResult = await submissionService.submit({
          formSubmission,
        })
        if (
          newFormSubmissionResult.isOffline &&
          !newFormSubmissionResult.isInPendingQueue
        ) {
          throw new OneBlinkAppsError(
            'You cannot submit this form while offline, please try again when connectivity is restored.',
            {
              isOffline: true,
            },
          )
        }

        if (isMounted.current) {
          setSubmitState({
            formSubmissionResult: newFormSubmissionResult,
            isSubmitting: false,
            submitError: null,
          })
        }
      } catch (error) {
        if (isMounted.current) {
          setSubmitState({
            formSubmissionResult: null,
            isSubmitting: false,
            submitError: error,
          })
        }
      }
    },
    [isMounted],
  )

  const handleSaveDraft = React.useCallback(
    async (newDraftSubmission: FormTypes.NewDraftSubmission) => {
      const draftSubmission: FormTypes.DraftSubmission = {
        ...newDraftSubmission,
        formsAppId,
      }
      setSaveDraftState({
        saveDraftError: null,
        isSavingDraft: true,
      })

      try {
        await draftService.addDraft(
          {
            title: form.name,
            formId: form.id,
            externalId: null,
            jobId: null,
          },
          draftSubmission,
        )

        if (isMounted.current) {
          setSaveDraftState({
            saveDraftError: null,
            isSavingDraft: false,
          })
        }
      } catch (error) {
        if (isMounted.current) {
          setSaveDraftState({
            saveDraftError: error,
            isSavingDraft: false,
          })
        }
      }
    },
    [isMounted],
  )

  const handleCancel = React.useCallback(() => {
    // handle cancel here...
  }, [isMounted])

  if (isSubmitting) {
    // Render submitting animation/loading
  }

  if (submitError) {
    // Render error while submitting
  }

  if (isSavingDraft) {
    // Render saving draft animation/loading
  }

  if (saveDraftError) {
    // Render error while saving draft
  }

  if (formSubmissionResult) {
    // Render submission success
  }

  return (
    <OneBlinkForm
      captchaSiteKey={captchaSiteKey}
      googleMapsApiKey={googleMapsApiKey}
      formsAppId={formsAppId}
      form={form}
      onCancel={handleCancel}
      onSubmit={handleSubmit}
      onSaveDraft={handleSaveDraft}
      attachmentRetentionInDays={1}
    />
  )
}

function App() {
  return (
    <IsOfflineContextProvider>
      <FormContainer />
    </IsOfflineContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`OneBlinkFormBaseProps`](../wiki/Exports#oneblinkformbaseprops) & { `form`: [`Form`](../wiki/FormTypes#form) ; `initialSubmission?`: { `[name: string]`: `unknown`;  } ; `resumeAtElement?`: [`FormElement`](../wiki/FormTypes#formelement)  } |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormControlled

▸ **OneBlinkFormControlled**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

Similar to [OneBlinkForm](../wiki/Exports#oneblinkform), however requires props to control the
`definition` and `submission` values.

#### Example

```tsx
import React from 'react'
import ReactDOM from 'react-dom'
import { FormTypes } from '@oneblink/types'
import {
  OneBlinkAppsError,
  draftService,
  submissionService,
} from '@oneblink/apps'
import {
  IsOfflineContextProvider,
  OneBlinkFormControlled,
  useIsMounted,
  useFormSubmissionState,
} from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'

const captchaSiteKey = 'ENTER_YOUR_SITE_KEY_HERE'
const googleMapsApiKey = 'ENTER_YOUR_MAPS_API_KEY_HERE'
const formsAppId = 1
const form: FormTypes.Form = {
  id: 1,
  name: 'Name of Form',
  description: '',
  organisationId: 'abc123',
  formsAppEnvironmentId: 1,
  formsAppIds: [],
  elements: [],
  isAuthenticated: false,
  isMultiPage: false,
  isInfoPage: false,
  publishStartDate: null,
  publishEndDate: null,
  postSubmissionAction: 'FORMS_LIBRARY',
  submissionEvents: [],
  tags: [],
}
const initialSubmission: Record<string, unknown> = {
  data: 1,
}

function FormContainer() {
  const isMounted = useIsMounted()

  const [{ definition, submission }, setFormSubmission] =
    useFormSubmissionState(form, initialSubmission)

  const [{ isSavingDraft, saveDraftError }, setSaveDraftState] =
    React.useState({
      isSavingDraft: false,
      saveDraftError: null,
    })

  const [
    { isSubmitting, submitError, formSubmissionResult },
    setSubmitState,
  ] = React.useState({
    formSubmissionResult: null,
    isSubmitting: false,
    submitError: null,
  })

  const handleSubmit = React.useCallback(
    async (newFormSubmission: FormTypes.NewFormSubmission) => {
      const formSubmission: FormSubmission = Object.assign(
        {},
        newFormSubmission,
        {
          formsAppId,
          jobId: null,
          externalId: null,
          draftId: null,
          preFillFormDataId: null,
        },
      )

      setSubmitState({
        formSubmissionResult: null,
        submitError: null,
        isSubmitting: true,
      })

      try {
        const newFormSubmissionResult = await submissionService.submit({
          formSubmission,
        })
        if (
          newFormSubmissionResult.isOffline &&
          !newFormSubmissionResult.isInPendingQueue
        ) {
          throw new OneBlinkAppsError(
            'You cannot submit this form while offline, please try again when connectivity is restored.',
            {
              isOffline: true,
            },
          )
        }

        if (isMounted.current) {
          setSubmitState({
            formSubmissionResult: newFormSubmissionResult,
            isSubmitting: false,
            submitError: null,
          })
        }
      } catch (error) {
        if (isMounted.current) {
          setSubmitState({
            formSubmissionResult: null,
            isSubmitting: false,
            submitError: error,
          })
        }
      }
    },
    [isMounted],
  )

  const handleSaveDraft = React.useCallback(
    async (newDraftSubmission: FormTypes.NewDraftSubmission) => {
      const draftSubmission: FormTypes.DraftSubmission = {
        ...newDraftSubmission,
        formsAppId,
      }
      setSaveDraftState({
        saveDraftError: null,
        isSavingDraft: true,
      })

      try {
        await draftService.addDraft(
          {
            title: form.name,
            formId: form.id,
            externalId: null,
            jobId: null,
          },
          draftSubmission,
        )

        if (isMounted.current) {
          setSaveDraftState({
            saveDraftError: null,
            isSavingDraft: false,
          })
        }
      } catch (error) {
        if (isMounted.current) {
          setSaveDraftState({
            saveDraftError: error,
            isSavingDraft: false,
          })
        }
      }
    },
    [isMounted],
  )

  const handleCancel = React.useCallback(() => {
    // handle cancel here...
  }, [])

  if (isSubmitting) {
    // Render submitting animation/loading
  }

  if (submitError) {
    // Render error while submitting
  }

  if (isSavingDraft) {
    // Render saving draft animation/loading
  }

  if (saveDraftError) {
    // Render error while saving draft
  }

  if (formSubmissionResult) {
    // Render submission success
  }

  return (
    <OneBlinkFormControlled
      captchaSiteKey={captchaSiteKey}
      googleMapsApiKey={googleMapsApiKey}
      formsAppId={formsAppId}
      definition={definition}
      submission={submission}
      setFormSubmission={setFormSubmission}
      onCancel={handleCancel}
      onSubmit={handleSubmit}
      onSaveDraft={handleSaveDraft}
    />
  )
}

function App() {
  return (
    <IsOfflineContextProvider>
      <FormContainer />
    </IsOfflineContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Implementing Controlled Auto Save

The [OneBlinkAutoSaveForm](../wiki/Exports#oneblinkautosaveform) component does not offer props to allow for a
controlled form (i.e. having access to `submission` and `definition` values).
To implement a controlled version of the `<OneBlinkAutoSaveForm />`
component, use the example component below.

```tsx
import * as React from 'react'
import {
  OneBlinkAutoSaveForm,
  OneBlinkFormControlled,
  useFormSubmissionAutoSaveState,
} from '@oneblink/apps-react'

function OneBlinkAutoSaveFormControlled({
  form,
  initialSubmission,
  autoSaveKey,
  onCancel,
  onSubmit,
  onSaveDraft,
  ...props
}: React.ComponentProps<typeof OneBlinkAutoSaveForm>) {
  const {
    definition,
    submission,
    isLoadingAutoSaveSubmission,
    isAutoSaveSubmissionAvailable,
    startNewSubmission,
    continueAutoSaveSubmission,
    handleSubmit,
    handleCancel,
    handleSaveDraft,
    setFormSubmission,
  } = useFormSubmissionAutoSaveState({
    form,
    initialSubmission,
    autoSaveKey,
    onCancel,
    onSubmit,
    onSaveDraft,
  })

  // This is just an example of how you could intercept
  // the change event when a user enters/selects a value
  // on the form.
  const customSetFormSubmission = React.useCallback(
    (formSubmission) => {
      setFormSubmission((currentFormSubmission) => {
        const newFormSubmission =
          typeof formSubmission === 'function'
            ? formSubmission(currentFormSubmission)
            : formSubmission

        // This is where you can access the updated
        // submission data or form definition.
        // You could even change the form definition
        // programmatically based on user inputs.
        console.log(
          'A change has occurred to the submission',
          newFormSubmission.submission,
        )
        newFormSubmission.definition.isInfoPage =
          !newFormSubmission.submission.doesTheUserNeedToSubmit

        return newFormSubmission
      })
    },
    [setFormSubmission],
  )

  if (isLoadingAutoSaveSubmission) {
    return <p>Checking for auto save data...</p>
  }

  if (isAutoSaveSubmissionAvailable) {
    return (
      <>
        <p>Do you want to use the auto save data?</p>
        <button onClick={startNewSubmission}>No, start again</button>
        <button onClick={continueAutoSaveSubmission}>
          Yes, continue
        </button>
      </>
    )
  }

  return (
    <OneBlinkFormControlled
      {...props}
      submission={submission}
      definition={definition}
      onCancel={handleCancel}
      onSubmit={handleSubmit}
      onSaveDraft={handleSaveDraft}
      setFormSubmission={customSetFormSubmission}
    />
  )
}

export default React.memo(OneBlinkAutoSaveFormControlled)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`OneBlinkFormBaseProps`](../wiki/Exports#oneblinkformbaseprops) & [`OneBlinkFormControlledProps`](../wiki/Exports#oneblinkformcontrolledprops) |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormStoreClearFiltersButton

▸ **OneBlinkFormStoreClearFiltersButton**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | { `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonClasses`\> ; `color?`: ``"error"`` \| ``"inherit"`` \| ``"primary"`` \| ``"secondary"`` \| ``"info"`` \| ``"success"`` \| ``"warning"`` ; `disableElevation?`: `boolean` ; `disableFocusRipple?`: `boolean` ; `disabled?`: `boolean` ; `endIcon?`: `ReactNode` ; `fullWidth?`: `boolean` ; `href?`: `string` ; `size?`: ``"small"`` \| ``"large"`` \| ``"medium"`` ; `startIcon?`: `ReactNode` ; `sx?`: `SxProps`<`Theme`\> ; `variant?`: ``"text"`` \| ``"outlined"`` \| ``"contained"``  } & `Omit`<{ `LinkComponent?`: `ElementType`<`any`\> ; `TouchRippleProps?`: `Partial`<`TouchRippleProps`\> ; `action?`: `Ref`<`ButtonBaseActions`\> ; `centerRipple?`: `boolean` ; `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonBaseClasses`\> ; `disableRipple?`: `boolean` ; `disableTouchRipple?`: `boolean` ; `disabled?`: `boolean` ; `focusRipple?`: `boolean` ; `focusVisibleClassName?`: `string` ; `onFocusVisible?`: `FocusEventHandler`<`any`\> ; `sx?`: `SxProps`<`Theme`\> ; `tabIndex?`: `number` ; `touchRippleRef?`: `Ref`<`TouchRippleActions`\>  }, ``"classes"``\> & `CommonProps` & `Omit`<`Pick`<`DetailedHTMLProps`<`ButtonHTMLAttributes`<`HTMLButtonElement`\>, `HTMLButtonElement`\>, ``"key"`` \| keyof `ButtonHTMLAttributes`<`HTMLButtonElement`\>\> & { `ref?`: ``null`` \| (`instance`: ``null`` \| `HTMLButtonElement`) => `void` \| `RefObject`<`HTMLButtonElement`\>  }, ``"children"`` \| ``"color"`` \| ``"disabled"`` \| ``"tabIndex"`` \| ``"size"`` \| keyof `CommonProps` \| ``"action"`` \| ``"centerRipple"`` \| ``"disableRipple"`` \| ``"disableTouchRipple"`` \| ``"focusRipple"`` \| ``"focusVisibleClassName"`` \| ``"LinkComponent"`` \| ``"onFocusVisible"`` \| ``"sx"`` \| ``"TouchRippleProps"`` \| ``"touchRippleRef"`` \| ``"disableFocusRipple"`` \| ``"variant"`` \| ``"href"`` \| ``"disableElevation"`` \| ``"endIcon"`` \| ``"fullWidth"`` \| ``"startIcon"``\> |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormStoreColumnsButton

▸ **OneBlinkFormStoreColumnsButton**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | { `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonClasses`\> ; `color?`: ``"error"`` \| ``"inherit"`` \| ``"primary"`` \| ``"secondary"`` \| ``"info"`` \| ``"success"`` \| ``"warning"`` ; `disableElevation?`: `boolean` ; `disableFocusRipple?`: `boolean` ; `disabled?`: `boolean` ; `endIcon?`: `ReactNode` ; `fullWidth?`: `boolean` ; `href?`: `string` ; `size?`: ``"small"`` \| ``"large"`` \| ``"medium"`` ; `startIcon?`: `ReactNode` ; `sx?`: `SxProps`<`Theme`\> ; `variant?`: ``"text"`` \| ``"outlined"`` \| ``"contained"``  } & `Omit`<{ `LinkComponent?`: `ElementType`<`any`\> ; `TouchRippleProps?`: `Partial`<`TouchRippleProps`\> ; `action?`: `Ref`<`ButtonBaseActions`\> ; `centerRipple?`: `boolean` ; `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonBaseClasses`\> ; `disableRipple?`: `boolean` ; `disableTouchRipple?`: `boolean` ; `disabled?`: `boolean` ; `focusRipple?`: `boolean` ; `focusVisibleClassName?`: `string` ; `onFocusVisible?`: `FocusEventHandler`<`any`\> ; `sx?`: `SxProps`<`Theme`\> ; `tabIndex?`: `number` ; `touchRippleRef?`: `Ref`<`TouchRippleActions`\>  }, ``"classes"``\> & `CommonProps` & `Omit`<`Pick`<`DetailedHTMLProps`<`ButtonHTMLAttributes`<`HTMLButtonElement`\>, `HTMLButtonElement`\>, ``"key"`` \| keyof `ButtonHTMLAttributes`<`HTMLButtonElement`\>\> & { `ref?`: ``null`` \| (`instance`: ``null`` \| `HTMLButtonElement`) => `void` \| `RefObject`<`HTMLButtonElement`\>  }, ``"children"`` \| ``"color"`` \| ``"disabled"`` \| ``"tabIndex"`` \| ``"size"`` \| keyof `CommonProps` \| ``"action"`` \| ``"centerRipple"`` \| ``"disableRipple"`` \| ``"disableTouchRipple"`` \| ``"focusRipple"`` \| ``"focusVisibleClassName"`` \| ``"LinkComponent"`` \| ``"onFocusVisible"`` \| ``"sx"`` \| ``"TouchRippleProps"`` \| ``"touchRippleRef"`` \| ``"disableFocusRipple"`` \| ``"variant"`` \| ``"href"`` \| ``"disableElevation"`` \| ``"endIcon"`` \| ``"fullWidth"`` \| ``"startIcon"``\> |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormStoreDownloadButton

▸ **OneBlinkFormStoreDownloadButton**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | { `classes?`: `Partial`<`ButtonClasses`\> & { `endIconLoadingEnd?`: `string` ; `loading?`: `string` ; `loadingIndicator?`: `string` ; `loadingIndicatorCenter?`: `string` ; `loadingIndicatorEnd?`: `string` ; `loadingIndicatorStart?`: `string` ; `root?`: `string` ; `startIconLoadingStart?`: `string`  } ; `loading?`: `boolean` ; `loadingIndicator?`: `ReactNode` ; `loadingPosition?`: ``"center"`` \| ``"end"`` \| ``"start"`` ; `sx?`: `SxProps`<`Theme`\>  } & `Omit`<{ `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonClasses`\> ; `color?`: ``"error"`` \| ``"inherit"`` \| ``"primary"`` \| ``"secondary"`` \| ``"info"`` \| ``"success"`` \| ``"warning"`` ; `disableElevation?`: `boolean` ; `disableFocusRipple?`: `boolean` ; `disabled?`: `boolean` ; `endIcon?`: `ReactNode` ; `fullWidth?`: `boolean` ; `href?`: `string` ; `size?`: ``"small"`` \| ``"large"`` \| ``"medium"`` ; `startIcon?`: `ReactNode` ; `sx?`: `SxProps`<`Theme`\> ; `variant?`: ``"text"`` \| ``"outlined"`` \| ``"contained"``  } & `Omit`<{ `LinkComponent?`: `ElementType`<`any`\> ; `TouchRippleProps?`: `Partial`<`TouchRippleProps`\> ; `action?`: `Ref`<`ButtonBaseActions`\> ; `centerRipple?`: `boolean` ; `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonBaseClasses`\> ; `disableRipple?`: `boolean` ; `disableTouchRipple?`: `boolean` ; `disabled?`: `boolean` ; `focusRipple?`: `boolean` ; `focusVisibleClassName?`: `string` ; `onFocusVisible?`: `FocusEventHandler`<`any`\> ; `sx?`: `SxProps`<`Theme`\> ; `tabIndex?`: `number` ; `touchRippleRef?`: `Ref`<`TouchRippleActions`\>  }, ``"classes"``\>, ``"classes"``\> & `Omit`<{ `LinkComponent?`: `ElementType`<`any`\> ; `TouchRippleProps?`: `Partial`<`TouchRippleProps`\> ; `action?`: `Ref`<`ButtonBaseActions`\> ; `centerRipple?`: `boolean` ; `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonBaseClasses`\> ; `disableRipple?`: `boolean` ; `disableTouchRipple?`: `boolean` ; `disabled?`: `boolean` ; `focusRipple?`: `boolean` ; `focusVisibleClassName?`: `string` ; `onFocusVisible?`: `FocusEventHandler`<`any`\> ; `sx?`: `SxProps`<`Theme`\> ; `tabIndex?`: `number` ; `touchRippleRef?`: `Ref`<`TouchRippleActions`\>  }, ``"classes"``\> & `CommonProps` & `Omit`<`Pick`<`DetailedHTMLProps`<`ButtonHTMLAttributes`<`HTMLButtonElement`\>, `HTMLButtonElement`\>, ``"key"`` \| keyof `ButtonHTMLAttributes`<`HTMLButtonElement`\>\> & { `ref?`: ``null`` \| (`instance`: ``null`` \| `HTMLButtonElement`) => `void` \| `RefObject`<`HTMLButtonElement`\>  }, ``"children"`` \| ``"color"`` \| ``"disabled"`` \| ``"tabIndex"`` \| ``"size"`` \| keyof `CommonProps` \| ``"action"`` \| ``"centerRipple"`` \| ``"disableRipple"`` \| ``"disableTouchRipple"`` \| ``"focusRipple"`` \| ``"focusVisibleClassName"`` \| ``"LinkComponent"`` \| ``"onFocusVisible"`` \| ``"sx"`` \| ``"TouchRippleProps"`` \| ``"touchRippleRef"`` \| ``"disableFocusRipple"`` \| ``"variant"`` \| ``"href"`` \| ``"loading"`` \| ``"disableElevation"`` \| ``"endIcon"`` \| ``"fullWidth"`` \| ``"startIcon"`` \| ``"loadingIndicator"`` \| ``"loadingPosition"``\> |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormStoreProvider

▸ **OneBlinkFormStoreProvider**(`«destructured»`): `Element`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `children` | `ReactNode` |
| › `form` | [`Form`](../wiki/FormTypes#form) |

#### Returns

`Element`

#### Defined in

[src/components/formStore/OneBlinkFormStoreProvider.tsx:14](https://github.com/oneblink/apps-react/blob/0d7177e/src/components/formStore/OneBlinkFormStoreProvider.tsx#L14)

___

### OneBlinkFormStoreRefreshButton

▸ **OneBlinkFormStoreRefreshButton**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | { `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonClasses`\> ; `color?`: ``"error"`` \| ``"inherit"`` \| ``"primary"`` \| ``"secondary"`` \| ``"info"`` \| ``"success"`` \| ``"warning"`` ; `disableElevation?`: `boolean` ; `disableFocusRipple?`: `boolean` ; `disabled?`: `boolean` ; `endIcon?`: `ReactNode` ; `fullWidth?`: `boolean` ; `href?`: `string` ; `size?`: ``"small"`` \| ``"large"`` \| ``"medium"`` ; `startIcon?`: `ReactNode` ; `sx?`: `SxProps`<`Theme`\> ; `variant?`: ``"text"`` \| ``"outlined"`` \| ``"contained"``  } & `Omit`<{ `LinkComponent?`: `ElementType`<`any`\> ; `TouchRippleProps?`: `Partial`<`TouchRippleProps`\> ; `action?`: `Ref`<`ButtonBaseActions`\> ; `centerRipple?`: `boolean` ; `children?`: `ReactNode` ; `classes?`: `Partial`<`ButtonBaseClasses`\> ; `disableRipple?`: `boolean` ; `disableTouchRipple?`: `boolean` ; `disabled?`: `boolean` ; `focusRipple?`: `boolean` ; `focusVisibleClassName?`: `string` ; `onFocusVisible?`: `FocusEventHandler`<`any`\> ; `sx?`: `SxProps`<`Theme`\> ; `tabIndex?`: `number` ; `touchRippleRef?`: `Ref`<`TouchRippleActions`\>  }, ``"classes"``\> & `CommonProps` & `Omit`<`Pick`<`DetailedHTMLProps`<`ButtonHTMLAttributes`<`HTMLButtonElement`\>, `HTMLButtonElement`\>, ``"key"`` \| keyof `ButtonHTMLAttributes`<`HTMLButtonElement`\>\> & { `ref?`: ``null`` \| (`instance`: ``null`` \| `HTMLButtonElement`) => `void` \| `RefObject`<`HTMLButtonElement`\>  }, ``"children"`` \| ``"color"`` \| ``"disabled"`` \| ``"tabIndex"`` \| ``"size"`` \| keyof `CommonProps` \| ``"action"`` \| ``"centerRipple"`` \| ``"disableRipple"`` \| ``"disableTouchRipple"`` \| ``"focusRipple"`` \| ``"focusVisibleClassName"`` \| ``"LinkComponent"`` \| ``"onFocusVisible"`` \| ``"sx"`` \| ``"TouchRippleProps"`` \| ``"touchRippleRef"`` \| ``"disableFocusRipple"`` \| ``"variant"`` \| ``"href"`` \| ``"disableElevation"`` \| ``"endIcon"`` \| ``"fullWidth"`` \| ``"startIcon"``\> |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkFormStoreTable

▸ **OneBlinkFormStoreTable**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `unknown` |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### OneBlinkReadOnlyForm

▸ **OneBlinkReadOnlyForm**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

Component for rendering a OneBlink Form in read-only mode. This component
will render the form with all inputs disabled but will **not** render the
submit, cancel and save draft buttons.

It is also recommended to import the `css` from this library as well.

```js
import { OneBlinkReadOnlyForm } from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'
```

#### Example

```tsx
import React from 'react'
import ReactDOM from 'react-dom'
import { FormTypes } from '@oneblink/apps'
import {
  IsOfflineContextProvider,
  OneBlinkReadOnlyForm,
  useIsMounted,
} from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'

const googleMapsApiKey = 'ENTER_YOUR_MAPS_API_KEY_HERE'
const formsAppId = 1
const form: FormTypes.Form = {
  id: 1,
  name: 'Name of Form',
  description: '',
  organisationId: 'abc123',
  formsAppEnvironmentId: 1,
  formsAppIds: [],
  elements: [],
  isAuthenticated: false,
  isMultiPage: false,
  isInfoPage: false,
  publishStartDate: null,
  publishEndDate: null,
  postSubmissionAction: 'FORMS_LIBRARY',
  submissionEvents: [],
  tags: [],
}

function FormContainer() {
  const isMounted = useIsMounted()

  const handleFormError = React.useCallback(() => {
    // handle form rendering error caused by a misconfigured form here...
  }, [isMounted])

  return (
    <OneBlinkReadOnlyForm
      googleMapsApiKey={googleMapsApiKey}
      initialSubmission={null}
      form={form}
    />
  )
}

function App() {
  return (
    <IsOfflineContextProvider>
      <FormContainer />
    </IsOfflineContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.form` | [`Form`](../wiki/FormTypes#form) |
| `props.googleMapsApiKey?` | `string` |
| `props.initialSubmission?` | `Object` |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### PaymentReceipt

▸ **PaymentReceipt**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

Component for rendering a OneBlink Form Payment Receipt. This component will
payment receipt but it is up to the developer to implement what happens when
the user clicks 'Done'.

It is also recommended to import the `css` from this library as well.

```js
import { PaymentReceipt } from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'
```

#### Example

```tsx
import React from 'react'
import ReactDOM from 'react-dom'
import { PaymentReceipt } from '@oneblink/apps-react'
import '@oneblink/apps-react/dist/styles.css'

function ReceiptContainer() {
  const handleDone = React.useCallback(async () => {
    console.log('All done!')
  }, [])
  const handleCancel = React.useCallback(async () => {
    console.log('Cancelled!')
  }, [])

  return <PaymentReceipt onDone={handleDone} onCancel={handleCancel} />
}

function App() {
  return (
    <IsOfflineContextProvider>
      <ReceiptContainer />
    </IsOfflineContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.onCancel` | (`submissionResult`: `FormSubmissionResult`) => `Promise`<`void`\> |
| `props.onDone` | (`submissionResult`: `FormSubmissionResult`) => `Promise`<`void`\> |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### ProgressBar

▸ **ProgressBar**(`props`): ``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

**NOTE**: Exotic components are not callable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Omit`<`LinearProgressProps`, ``"value"`` \| ``"variant"``\> & { `progress`: `number`  } |

#### Returns

``null`` \| `ReactElement`<`any`, `string` \| `JSXElementConstructor`<`any`\>\>

#### Defined in

node_modules/@types/react/index.d.ts:353

___

### useAuth

▸ **useAuth**(): [`AuthContextValue`](../wiki/Exports#authcontextvalue)

A React hook for containing state associated the current user. **This hook
requires [`<AuthContextProvider />`](./AuthContextProvider.html) to be
present in your component tree.**

Example

```js
import { useAuth } from '@oneblink/apps-react'

function Component() {
  const { isLoggedIn, userProfile, userFriendlyName, isUsingFormsKey } =
    useAuth()
}
```

#### Returns

[`AuthContextValue`](../wiki/Exports#authcontextvalue)

#### Defined in

[src/hooks/useAuth.tsx:138](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useAuth.tsx#L138)

___

### useBooleanState

▸ **useBooleanState**(`defaultValue`): [state: boolean, setTrue: Function, setFalse: Function, toggle: Function]

This function is a react hook for boolean state that comes with
`useCallback`s for 'turning on', 'turning off' and toggling the state.

## Return

The return type of `useBooleanState(true)` is an array where:

- The first item is a `boolean` (the state).
- The second item is `() => void` (a function that sets the state to true).
- The third item is `() => void` (a function that sets the state to false).
- The fourth item is `() => void` (a function that toggles the state to the
  opposite of what it currently is).

As such, the items in the array can be destructured and named whatever you
like:

```js
import { useBooleanState } from '@oneblink/apps-react'

const [dialogIsOpen, openDialog, closeDialog, toggleDialog] =
  useBooleanState(true)
```

These properties can then be used like:

```js
openDialog()
closeDialog()
toggleDialog()
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `defaultValue` | `boolean` |

#### Returns

[state: boolean, setTrue: Function, setFalse: Function, toggle: Function]

#### Defined in

[src/hooks/useBooleanState.tsx:38](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useBooleanState.tsx#L38)

___

### useClickOutsideElement

▸ **useClickOutsideElement**(`ref`, `callback`): `void`

This function is a react hook for watching for click events outside of a
particular element. The hook will add and remove its own `eventListener`.

- For performance reasons, it is important to pass a memoised function as the
  callback argument, eg:

```js
React.useCallback(() => {}, [])
```

## Example

```js
import * as React from 'react'
import { useClickOutsideElement } from '@oneblink/apps-react'

const MyComponent = () => {
  const narrowDivRef = React.useRef(null)
  useClickOutsideElement(
    narrowDivRef,
    React.useCallback(() => {
      console.log('Wide Div was clicked outside of narrow div...')
    }, []),
  )

  return (
    <div className="wide-div">
      <div ref={narrowDivRef} className="narrow-div"></div>
    </div>
  )
}

export default MyComponent
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `ref` | `Object` |
| `ref.current` | ``null`` \| `HTMLElement` |
| `callback` | () => `void` |

#### Returns

`void`

#### Defined in

[src/hooks/useClickOutsideElement.ts:42](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useClickOutsideElement.ts#L42)

___

### useDrafts

▸ **useDrafts**(): [`DraftsContextValue`](../wiki/Exports#draftscontextvalue)

React hook to get the context value for Drafts. Will throw an Error if used
outside of the `<DraftsContextProvider />` component.

#### Returns

[`DraftsContextValue`](../wiki/Exports#draftscontextvalue)

#### Defined in

[src/hooks/useDrafts.tsx:263](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useDrafts.tsx#L263)

___

### useFormSubmissionAutoSaveState

▸ **useFormSubmissionAutoSaveState**(`options`): `Object`

Use this if you want to implement a controlled auto saving form. See
[OneBlinkFormControlled](../wiki/Exports#oneblinkformcontrolled) for a full example. If you do not need to
control the `submission` or `definition` properties, you can use the
[OneBlinkAutoSaveForm](../wiki/Exports#oneblinkautosaveform) component.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.autoSaveKey` | `string` |
| `options.form` | [`Form`](../wiki/FormTypes#form) |
| `options.initialSubmission?` | `Object` |
| `options.onCancel` | () => `unknown` |
| `options.onSaveDraft?` | (`newDraftSubmission`: `NewDraftSubmission`) => `unknown` |
| `options.onSubmit` | (`newFormSubmission`: `NewFormSubmission`) => `unknown` |
| `options.removeAutoSaveDataBeforeSaveDraft?` | `boolean` |
| `options.removeAutoSaveDataBeforeSubmit?` | `boolean` |
| `options.resumeAtElement?` | [`FormElement`](../wiki/FormTypes#formelement) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `continueAutoSaveSubmission` | () => `void` |
| `definition` | [`Form`](../wiki/FormTypes#form) |
| `handleCancel` | () => `void` |
| `handleNavigateAway` | () => `void` |
| `handleSaveDraft` | `undefined` \| (`newDraftSubmission`: `NewDraftSubmission`) => `void` |
| `handleSubmit` | (`submissionResult`: `NewFormSubmission`) => `void` |
| `isAutoSaveSubmissionAvailable` | `boolean` |
| `isLoadingAutoSaveSubmission` | `boolean` |
| `lastElementUpdated` | `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) |
| `setFormSubmission` | `Dispatch`<`SetStateAction`<{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) ; `submission`: { `[name: string]`: `unknown`;  } = defaultData }\>\> |
| `startNewSubmission` | () => `void` |
| `submission` | { `[name: string]`: `unknown`;  } |

#### Defined in

[src/hooks/useFormSubmissionAutoSaveState.ts:17](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useFormSubmissionAutoSaveState.ts#L17)

___

### useFormSubmissionState

▸ **useFormSubmissionState**(`form`, `initialSubmission?`, `lastElementUpdated?`): [{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) ; `submission`: { `[name: string]`: `unknown`;  } = defaultData }, `Dispatch`<`SetStateAction`<{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) ; `submission`: { `[name: string]`: `unknown`;  } = defaultData }\>\>]

This function is a simple wrapper around the react hook `useState()`. The
results can be passed to the [`<OneBlinkForm
/>`](https://oneblink.github.io/apps-react/somewhere) //TODO: Fix link
component.

## Example

```js
import {
  useFormSubmissionState,
  OneBlinkFormControlled,
} from '@oneblink/apps-react'

function Uncontrolled({ form, initialSubmission, ...props }) {
  const [{ definition, submission }, setFormSubmission] =
    useFormSubmissionState(form, initialSubmission)

  return (
    <OneBlinkFormControlled
      {...props}
      definition={definition}
      submission={submission}
      setFormSubmission={setFormSubmission}
      lastElementUpdated={lastElementUpdated}
    />
  )
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `form` | [`Form`](../wiki/FormTypes#form) | The OneBlink Form to render |
| `initialSubmission?` | `Object` | The initial submission data to populate the form with |
| `lastElementUpdated?` | [`FormElement`](../wiki/FormTypes#formelement) |  |

#### Returns

[{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) ; `submission`: { `[name: string]`: `unknown`;  } = defaultData }, `Dispatch`<`SetStateAction`<{ `definition`: [`Form`](../wiki/FormTypes#form) ; `lastElementUpdated`: `undefined` \| [`FormElement`](../wiki/FormTypes#formelement) ; `submission`: { `[name: string]`: `unknown`;  } = defaultData }\>\>]

#### Defined in

[src/hooks/useFormSubmissionState.tsx:41](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useFormSubmissionState.tsx#L41)

___

### useIsMounted

▸ **useIsMounted**(): `Object`

This function is a react hook for determining whether the consuming component
is currently mounted on the DOM.

## Example

```js
import { useIsMounted } from '@oneblink/apps-react'

const isMounted = useIsMounted()

if (isMounted.current) {
  // DO SOMETHING HERE
}
```

#### Returns

`Object`

| Name | Type | Description |
| :------ | :------ | :------ |
| `current` | `boolean` | Whether the current component is mounted. |

#### Defined in

[src/hooks/useIsMounted.ts:21](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useIsMounted.ts#L21)

___

### useIsOffline

▸ **useIsOffline**(): `boolean`

This function is a react hook for determining whether an application is in an
offline state.

- **This component requires
  [`<IsOfflineContextProvider/>`](./IsOfflineContextProvider.html) to be
  present in your component tree.**

## Example

```js
import { useIsOffline } from '@oneblink/apps-react'

const isOffline = useIsOffline()
```

#### Returns

`boolean`

#### Defined in

[src/hooks/useIsOffline.tsx:94](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useIsOffline.tsx#L94)

___

### useLoadDataState

▸ **useLoadDataState**<`T`\>(`onLoad`): [state: LoadDataState<T\>, handleLoad: Function, setResult: React.Dispatch<React.SetStateAction<T\>\>]

This function is a react hook for managing the state involved with loading
data.

## Example

```js
import { useLoadDataState } from '@oneblink/apps-react'
const fetchData = async () => {
  const response = await fetch(`https://some-website.com/api?data=data`)

  if (!response.ok) {
    const text = await response.text()
    throw new Error(text)
  }

  return await response.json()
}

const MyComponent = () => {
  const [state, refresh, setResult] = useLoadDataState(fetchData)

  switch (state.status) {
    case 'LOADING':
      return <Loading />
    case 'ERROR':
      return <Error message={state.error} />
    case 'SUCCESS':
    // RENDER UI
  }
}

export default MyComponent
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onLoad` | (`abortSignal?`: `AbortSignal`) => `Promise`<`T`\> | The function that fetches your data. Should be a Promise that returns your data |

#### Returns

[state: LoadDataState<T\>, handleLoad: Function, setResult: React.Dispatch<React.SetStateAction<T\>\>]

#### Defined in

[src/hooks/useLoadDataState.ts:58](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useLoadDataState.ts#L58)

___

### useLogin

▸ **useLogin**(`options`): `Object`

This function is a react hook to help writing your own login screen.

## Example

```jsx
import * as React from 'react'
import { useHistory } from 'react-router-dom'
import { useLogin } from '@oneblink/apps-react'

function App() {
  const history = useHistory()

  const [username, setUsername] = React.useState('')
  const [password, setPassword] = React.useState('')
  const [newPasswordConfirmed, setNewPasswordConfirmed] = React.useState('')
  const [newPassword, setNewPassword] = React.useState('')
  const [code, setCode] = React.useState('')

  const onLogin = React.useCallback(() => {
    history.push('/')
  }, [history])

  const {
    // Login
    loginWithGoogle,
    loginWithUsernamePassword,
    isLoggingIn,
    // Reset Temp Password
    isPasswordTemporary,
    isResettingTemporaryPassword,
    resetTemporaryPassword,
    // MFA Password
    isMfaCodeRequired,
    isSubmittingMfaCode,
    submitMfaCode,
    // Login Errors
    loginError,
    clearLoginError,
    // Showing Forgot Password
    isShowingForgotPassword,
    showForgotPassword,
    hideForgotPassword,
    // Sending Forgot Password Code
    isSendingForgotPasswordCode,
    sendForgotPasswordCode,
    // Resetting Forgotten Password
    hasSentForgotPasswordCode,
    isResettingForgottenPassword,
    resetForgottenPassword,
    // Forgot Password Errors
    forgotPasswordError,
    clearForgotPasswordError,
    // Validation
    usernameValidation,
    passwordValidation,
    codeValidation,
    newPasswordValidation,
    newPasswordConfirmedValidation,
  } = useLogin({
    username,
    password,
    newPassword,
    newPasswordConfirmed,
    code,
    onLogin,
  })

  if (hasSentForgotPasswordCode) {
    return (
      <form
        onSubmit={(e) => {
          e.preventDefault()
          resetForgottenPassword()
        }}
      >
        <p>We have sent you a password reset code via email. Enter it below to reset your password.</p>

        <input
          type="password"
          placeholder="Code"
          value={code}
          onChange={(e) => setCode(e.target.value)}
        />

        <input
          type="password"
          placeholder="New Password"
          value={newPassword}
          onChange={(e) => setNewPassword(e.target.value)}
        />

        <input
          type="password"
          placeholder="Confirm Password"
          value={newPassword}
          onChange={(e) => setNewPasswordConfirmed(e.target.value)}
        />

        <button
          type="submit"
          disabled={isResettingForgottenPassword || codeValidation.isInvalid || newPasswordValidation.isInvalid || newPasswordConfirmedValidation.isInvalid}
        >
          Change Password
        </button>

        <p>Password Requirements</p>
        <p>Contains a lowercase letter: {validation.hasLowercaseLetter ? 'Yes' : 'No'}</p>
        <p>Contains an upper case letter: {validation.hasUpperCaseLetter ? 'Yes' : 'No'}</p>
        <p>Contains a number: {validation.hasNumber ? 'Yes' : 'No'}</p>
        <p>Contains a special character: {validation.hasSpecialCharacter ? 'Yes' : 'No'}</p>
        <p>Contains at least 8 characters: {validation.hasMinLength ? 'Yes' : 'No'}</p>

        {forgotPasswordError && (
          <p>{forgotPasswordError.message}</p>
          <button type="button" onClick={clearForgotPasswordError}>Clear Error</button>
        )}
      </form>
    )
  }

  if (isShowingForgotPassword) {
    return (
      <form
        onSubmit={(e) => {
          e.preventDefault()
          sendForgotPasswordCode()
        }}
      >
        <p>Enter your email address and we will send you a code to reset your password.</p>

        <input
          type="email"
          placeholder="Email Address"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
        />

        <p>
          <a onClick={hideForgotPassword}>Remembered your password?</a>
        </p>

        <button
          type="submit"
          disabled={isSendingForgotPasswordCode || usernameValidation.isInvalid}
        >
          Reset Password
        </button>

        {forgotPasswordError && (
          <p>{forgotPasswordError.message}</p>
          <button type="button" onClick={clearForgotPasswordError}>Clear Error</button>
        )}
      </form>
    )
  }

  if (isPasswordTemporary) {
    return (
      <form
        onSubmit={(e) => {
          e.preventDefault()
          resetTemporaryPassword()
        }}
      >
        <p>The password you entered was only temporary and must be reset for security purposes. Please enter your new password below to continue.</p>

        <input
          type="password"
          placeholder="New Password"
          value={newPassword}
          onChange={(e) => setNewPassword(e.target.value)}
        />

        <input
          type="password"
          placeholder="Confirm Password"
          value={newPassword}
          onChange={(e) => setNewPasswordConfirmed(e.target.value)}
        />

        <button
          type="submit"
          disabled={isResettingTemporaryPassword || newPasswordValidation.isInvalid || newPasswordConfirmedValidation.isInvalid}
        >
          Change Password &amp; Sign In
        </button>

        <p>Password Requirements</p>
        <p>Contains a lowercase letter: {validation.hasLowercaseLetter ? 'Yes' : 'No'}</p>
        <p>Contains an upper case letter: {validation.hasUpperCaseLetter ? 'Yes' : 'No'}</p>
        <p>Contains a number: {validation.hasNumber ? 'Yes' : 'No'}</p>
        <p>Contains a special character: {validation.hasSpecialCharacter ? 'Yes' : 'No'}</p>
        <p>Contains at least 8 characters: {validation.hasMinLength ? 'Yes' : 'No'}</p>

        {loginError && (
          <p>{loginError.message}</p>
          <button type="button" onClick={clearLoginError}>Clear Error</button>
        )}
      </form>
    )
  }

  if (isMfaCodeRequired) {
    return (
      <form
        onSubmit={(e) => {
          e.preventDefault()
          submitMfaCode()
        }}
      >
        <p>Enter the 6-digit code found in your authenticator app.</p>

        <input
          type="password"
          placeholder="Code"
          value={code}
          onChange={(e) => setCode(e.target.value)}
        />

        <button
          type="submit"
          disabled={isSubmittingMfaCode || codeValidation.isInvalid}
        >
          Sign In
        </button>

        {loginError && (
          <p>{loginError.message}</p>
          <button type="button" onClick={clearLoginError}>Clear Error</button>
        )}
      </form>
    )
  }

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault()
        loginWithUsernamePassword()
      }}
    >
      <p>Sign in with your email address and password.</p>
      <input
        type="email"
        placeholder="Email Address"
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />

      <input
        type="password"
        placeholder="New Password"
        value={newPassword}
        onChange={(e) => setNewPassword(e.target.value)}
      />

      <p>
        <a onClick={showForgotPassword}>Forgot your password?</a>
      </p>

      <button
        type="submit"
        disabled={isLoggingIn || usernameValidation.isInvalid || passwordValidation.isInvalid}
      >
        {children}
      </button>

      <p>or</p>

      <button
        type="button"
        onClick={loginWithGoogle}
      >
        <img
          alt="Google"
          src="google-sign-in.png"
        />
        <span>Sign in with Google</span>
      </button>

      {loginError && (
        <p>{loginError.message}</p>
        <button type="button" onClick={clearLoginError}>Clear Error</button>
      )}
    </form>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Object` |  |
| `options.code` | `string` | The code sent to the user after requesting a password reset by starting the "forgot password" process. |
| `options.newPassword` | `string` | The new password entered by the user if changing their password. |
| `options.newPasswordConfirmed` | `string` | The new password repeated by the user if changing their password to ensure they do type it in wrong. |
| `options.password` | `string` | The password entered by the user. |
| `options.username` | `string` | The email address entered by the user. |

#### Returns

`Object`

| Name | Type | Description |
| :------ | :------ | :------ |
| `clearForgotPasswordError` | () => `void` | Set `forgotPasswordError` back to `null`. |
| `clearLoginError` | () => `void` | Set `loginError` back to `null`. |
| `codeValidation` | { `isInvalid`: `boolean`  } | - |
| `codeValidation.isInvalid` | `boolean` | `true` if the `code` argument is invalid. |
| `forgotPasswordError` | `Error` \| ``null`` | Set if an error occurs while processing `sendForgotPasswordCode()` or `resetForgottenPassword()`. |
| `hasSentForgotPasswordCode` | `boolean` | `true` if the forgot password code has been successfully sent to the user. |
| `hideForgotPassword` | () => `void` | Set `isShowingForgotPassword` to `false`. |
| `isLoggingIn` | `boolean` | `true` while processing `loginWithUsernamePassword()`. |
| `isMfaCodeRequired` | `boolean` | `true` if the user logged in using MFA and a code is required to finish the login attempt. Prompt the user for a code and call `submitMfaCode()`. |
| `isPasswordTemporary` | `boolean` | `true` if the user logged in using a temporary password. Prompt the user for a new password and call `resetTemporaryPassword()`. |
| `isResettingForgottenPassword` | `boolean` | `true` while processing `resetForgottenPassword()`. |
| `isResettingTemporaryPassword` | `boolean` | `true` while processing `resetTemporaryPassword()`. |
| `isSendingForgotPasswordCode` | `boolean` | `true` while processing `sendForgotPasswordCode()`. |
| `isShowingForgotPassword` | `boolean` | `true` when showing the forgot password flow. |
| `isSubmittingMfaCode` | `boolean` | `true` while processing `submitMfaCode()`. |
| `loginError` | `Error` \| ``null`` | Set if an error occurs while processing `loginWithUsernamePassword()` or `resetTemporaryPassword()`. |
| `loginWithGoogle` | () => `void` | Open redirect user to the Google sign-in page. |
| `loginWithUsernamePassword` | () => `void` | Attempt to use the `username` and `password` arguments to create a session. Will call `onLogin()` if successful, otherwise will set `loginError`. |
| `newPasswordConfirmedValidation` | { `isInvalid`: `boolean`  } | - |
| `newPasswordConfirmedValidation.isInvalid` | `boolean` | `true` if the `newPasswordConfirmed` argument is invalid (must match the `newPassword` argument). |
| `newPasswordValidation` | { `hasLowercaseLetter`: `boolean` ; `hasMinLength`: `boolean` ; `hasNumber`: `boolean` ; `hasSpecialCharacter`: `boolean` ; `hasUpperCaseLetter`: `boolean` ; `isInvalid`: `boolean`  } | - |
| `newPasswordValidation.hasLowercaseLetter` | `boolean` | `true` if the `newPassword` argument has a lowercase letter (required to be valid). |
| `newPasswordValidation.hasMinLength` | `boolean` | `true` if the `newPassword` argument has at least the minimum number of characters (required to be valid). |
| `newPasswordValidation.hasNumber` | `boolean` | `true` if the `newPassword` argument has a number (required to be valid). |
| `newPasswordValidation.hasSpecialCharacter` | `boolean` | `true` if the `newPassword` argument has a special character (required to be valid). |
| `newPasswordValidation.hasUpperCaseLetter` | `boolean` | `true` if the `newPassword` argument has an uppercase letter (required to be valid). |
| `newPasswordValidation.isInvalid` | `boolean` | `true` if the `newPassword` argument is invalid. |
| `passwordValidation` | { `isInvalid`: `boolean`  } | - |
| `passwordValidation.isInvalid` | `boolean` | `true` if the `password` argument is invalid. |
| `resetForgottenPassword` | () => `void` | Attempt to use the `code`, `newPassword`, and `newPasswordConfirmed` arguments to reset the user's password. A failed request will set `forgotPasswordError`. |
| `resetTemporaryPassword` | () => `void` | Attempt to use `newPassword` and `newPasswordConfirmed` arguments to reset the user's password and create a session. Will call `onLogin()` if successful, otherwise will set `loginError`. |
| `sendForgotPasswordCode` | () => `void` | Attempt to use the `username` argument to start the forgot password process. This will send the user an email with a code to enter. A failed request will set `forgotPasswordError`. |
| `showForgotPassword` | () => `void` | Set `isShowingForgotPassword` to `true`. |
| `submitMfaCode` | () => `void` | Attempt to use `code` argument to submit the MFA code and create a session. Will call `onLogin()` if successful, otherwise will set `loginError`. |
| `usernameValidation` | { `isInvalid`: `boolean`  } | - |
| `usernameValidation.isInvalid` | `boolean` | `true` if the `username` argument is invalid. |

#### Defined in

[src/hooks/useLogin.ts:305](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useLogin.ts#L305)

___

### useNullableState

▸ **useNullableState**<`T`\>(`defaultValue`): [state: T \| null, setState: React.Dispatch<React.SetStateAction<T \| null\>\>, clearState: Function]

This function is a react hook for state of type of your choosing. It comes
with two memoized functions, one for setting state and one for clearing it.

The items returned in the array can be destructured and named whatever you
like:

```js
import { useNullableState } from '@oneblink/apps-react'

const startingProfile = {
  name: 'Forest Gump',
  profession: 'Military, Athlete, Other',
}

const [userProfile, setUserProfile, unsetUserProfile] =
  useBooleanState(startingProfile)
```

`setUserProfile` can then be called with an object of type `T` like:

```js
setUserProfile({
  name: 'Walter White',
  profession: 'Chemistry Teacher (Secondary School), Other',
})
```

And `unsetUserProfile` can be called like:

```js
unsetUserProfile()
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `defaultValue` | ``null`` \| `T` |

#### Returns

[state: T \| null, setState: React.Dispatch<React.SetStateAction<T \| null\>\>, clearState: Function]

#### Defined in

[src/hooks/useNullableState.ts:40](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useNullableState.ts#L40)

___

### useSignUp

▸ **useSignUp**(`«destructured»`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `firstName?` | `string` |
| › `formsAppId` | `number` |
| › `lastName?` | `string` |
| › `username` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `clearSignUpError` | () => `void` |
| `isSigningUp` | `boolean` |
| `signUpComplete` | `boolean` |
| `signUpError` | ``null`` \| `Error` |
| `signUpWithUserDetails` | () => `Promise`<`void`\> |
| `usernameValidation` | { `isInvalid`: `boolean` = !username.match(
        /^[a-zA-Z0-9.!#$%&'*+/=?^\_\`{\|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$/,
      ) } |
| `usernameValidation.isInvalid` | `boolean` |

#### Defined in

[src/hooks/useSignUp.ts:4](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useSignUp.ts#L4)

## Components

### IsOfflineContextProvider

▸ **IsOfflineContextProvider**(`props`): `Element`

IsOfflineContextProvider is a React Component that provides the `isOffline`
state for components further down your component tree to consume. It should
be used to wrap the components requiring the state.

- **This component is required in your component tree to be able to consume the
  [`useIsOffline`](./useIsOffline.html) hook.**

### Usage

```jsx
import { IsOfflineContextProvider } from '@oneblink/apps-react'

const TopLevelComponent = () => {
  return (
    <IsOfflineContextProvider>
      <div>
        <ComponentThatRequiresOfflineState />
      </div>
    </IsOfflineContextProvider>
  )
}

export default TopLevelComponent
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `Object` |
| `props.children` | `ReactNode` |

#### Returns

`Element`

#### Defined in

[src/hooks/useIsOffline.tsx:61](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/useIsOffline.tsx#L61)

___

### PendingSubmissionsContextProvider

▸ **PendingSubmissionsContextProvider**(`props`): `Element`

React Component that provides the context for the `usePendingSubmissions()`
hook to be used by components further down your component tree. **It should
only be included in your component tree once and ideally at the root of the
application.**

#### Example

```jsx
import * as React from 'react'
import { PendingSubmissionsContextProvider } from '@oneblink/apps-react'

function Component() {
  const pendingSubmissionsContext = usePendingSubmissions()
  // use pending submissions here
}

function App() {
  return (
    <PendingSubmissionsContextProvider
      isPendingQueueEnabled
      successNotificationTimeoutMs={3000}
    >
      <Component />
    </PendingSubmissionsContextProvider>
  )
}

const root = document.getElementById('root')
if (root) {
  ReactDOM.render(<App />, root)
}
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `props` | `Object` |  |
| `props.children` | `ReactNode` | Your application components |
| `props.isPendingQueueEnabled` | `boolean` | `true` if pending queue is enabled, otherwise `false`. Can be used prevent offline submissions from being processed. |
| `props.successNotificationTimeoutMs?` | `number` | When a submission is processed successfully the `isShowingSuccessNotification` will be temporarily set to `true`, it will be set back to `false` after 5 seconds. This prop will allow you to customise how long to wait before hiding the notification with a milliseconds value. |

#### Returns

`Element`

#### Defined in

[src/hooks/usePendingSubmissions.tsx:93](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/usePendingSubmissions.tsx#L93)

## Hooks

### usePendingSubmissions

▸ **usePendingSubmissions**(): [`PendingSubmissionsContextValue`](../wiki/Exports#pendingsubmissionscontextvalue)

React hook to get the context value for Pending Submissions. Will throw an
Error if used outside of the `<PendingSubmissionsContextProvider />`
component.

#### Returns

[`PendingSubmissionsContextValue`](../wiki/Exports#pendingsubmissionscontextvalue)

#### Defined in

[src/hooks/usePendingSubmissions.tsx:270](https://github.com/oneblink/apps-react/blob/0d7177e/src/hooks/usePendingSubmissions.tsx#L270)
