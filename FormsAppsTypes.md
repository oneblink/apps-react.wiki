# Namespace: FormsAppsTypes

## Table of contents

### Type Aliases

- [AppleTouchStartupImage](../wiki/FormsAppsTypes#appletouchstartupimage)
- [ApprovalsApp](../wiki/FormsAppsTypes#approvalsapp)
- [ApprovalsStyles](../wiki/FormsAppsTypes#approvalsstyles)
- [BaseFormsAppStyles](../wiki/FormsAppsTypes#baseformsappstyles)
- [BaseFormsAppsDraft](../wiki/FormsAppsTypes#baseformsappsdraft)
- [ButtonConfiguration](../wiki/FormsAppsTypes#buttonconfiguration)
- [EmailSubscription](../wiki/FormsAppsTypes#emailsubscription)
- [FormStoreApp](../wiki/FormsAppsTypes#formstoreapp)
- [FormStoreAppForm](../wiki/FormsAppsTypes#formstoreappform)
- [FormStoreStyles](../wiki/FormsAppsTypes#formstorestyles)
- [FormsApp](../wiki/FormsAppsTypes#formsapp)
- [FormsAppBaseMenuItem](../wiki/FormsAppsTypes#formsappbasemenuitem)
- [FormsAppConfiguration](../wiki/FormsAppsTypes#formsappconfiguration)
- [FormsAppContainerMenuItem](../wiki/FormsAppsTypes#formsappcontainermenuitem)
- [FormsAppFormMenuItem](../wiki/FormsAppsTypes#formsappformmenuitem)
- [FormsAppHostnameConfiguration](../wiki/FormsAppsTypes#formsapphostnameconfiguration)
- [FormsAppHrefMenuItem](../wiki/FormsAppsTypes#formsapphrefmenuitem)
- [FormsAppMenuItem](../wiki/FormsAppsTypes#formsappmenuitem)
- [FormsAppPWASettings](../wiki/FormsAppsTypes#formsapppwasettings)
- [FormsAppScreenMenuItem](../wiki/FormsAppsTypes#formsappscreenmenuitem)
- [FormsAppSendingAddress](../wiki/FormsAppsTypes#formsappsendingaddress)
- [FormsAppSendingAddressMailgun](../wiki/FormsAppsTypes#formsappsendingaddressmailgun)
- [FormsAppSendingAddressResponse](../wiki/FormsAppsTypes#formsappsendingaddressresponse)
- [FormsAppSendingAddressSES](../wiki/FormsAppsTypes#formsappsendingaddressses)
- [FormsAppUser](../wiki/FormsAppsTypes#formsappuser)
- [FormsAppUserBase](../wiki/FormsAppsTypes#formsappuserbase)
- [FormsAppUserSubscription](../wiki/FormsAppsTypes#formsappusersubscription)
- [FormsAppsDraft](../wiki/FormsAppsTypes#formsappsdraft)
- [FormsListFormsApp](../wiki/FormsAppsTypes#formslistformsapp)
- [FormsListStyles](../wiki/FormsAppsTypes#formsliststyles)
- [NewApprovalsApp](../wiki/FormsAppsTypes#newapprovalsapp)
- [NewFormStoreApp](../wiki/FormsAppsTypes#newformstoreapp)
- [NewFormsApp](../wiki/FormsAppsTypes#newformsapp)
- [NewFormsAppUser](../wiki/FormsAppsTypes#newformsappuser)
- [NewFormsAppsDraft](../wiki/FormsAppsTypes#newformsappsdraft)
- [NewFormsListFormsApp](../wiki/FormsAppsTypes#newformslistformsapp)
- [NewTilesFormsApp](../wiki/FormsAppsTypes#newtilesformsapp)
- [NewVolunteersFormsApp](../wiki/FormsAppsTypes#newvolunteersformsapp)
- [OrganisationAppUser](../wiki/FormsAppsTypes#organisationappuser)
- [PushSubscription](../wiki/FormsAppsTypes#pushsubscription)
- [SolutionsApp](../wiki/FormsAppsTypes#solutionsapp)
- [TilesFormsApp](../wiki/FormsAppsTypes#tilesformsapp)
- [TilesStyles](../wiki/FormsAppsTypes#tilesstyles)
- [VolunteersFormsApp](../wiki/FormsAppsTypes#volunteersformsapp)
- [VolunteersStyles](../wiki/FormsAppsTypes#volunteersstyles)
- [\_FormsApp](../wiki/FormsAppsTypes#_formsapp)
- [\_NewFormsApp](../wiki/FormsAppsTypes#_newformsapp)

## Type Aliases

### AppleTouchStartupImage

Ƭ **AppleTouchStartupImage**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `href` | `string` |
| `media` | { `deviceHeightPixels`: `number` ; `devicePixelRatio`: `number` ; `deviceWidthPixels`: `number`  } |
| `media.deviceHeightPixels` | `number` |
| `media.devicePixelRatio` | `number` |
| `media.deviceWidthPixels` | `number` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:194

___

### ApprovalsApp

Ƭ **ApprovalsApp**: [`NewApprovalsApp`](../wiki/FormsAppsTypes#newapprovalsapp) & [`_FormsApp`](../wiki/FormsAppsTypes#_formsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:338

___

### ApprovalsStyles

Ƭ **ApprovalsStyles**: [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:60

___

### BaseFormsAppStyles

Ƭ **BaseFormsAppStyles**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `contrastColour?` | `string` | Contrast colour applied against the highlight colour |
| `customCss?` | `string` | CSS applied to the Forms App |
| `foregroundColour?` | `string` | Foreground colour of banner in Forms App |
| `highlightColour?` | `string` | Highlight colour for elements that should stand out |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:48

___

### BaseFormsAppsDraft

Ƭ **BaseFormsAppsDraft**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `drafts` | [`FormsAppDraft`](../wiki/SubmissionTypes#formsappdraft)[] |
| `formsAppId` | `number` |
| `formsAppUserUsername` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:373

___

### ButtonConfiguration

Ƭ **ButtonConfiguration**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `icon?` | `string` | The icon to display on the button. Must be a valid Material Icon code as it appears here: https://fonts.google.com/icons |
| `label?` | `string` | The text to display on the button. |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:63

___

### EmailSubscription

Ƭ **EmailSubscription**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `clarificationReceived?` | `boolean` |
| `newApproval?` | `boolean` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:465

___

### FormStoreApp

Ƭ **FormStoreApp**: [`NewFormStoreApp`](../wiki/FormsAppsTypes#newformstoreapp) & [`_FormsApp`](../wiki/FormsAppsTypes#_formsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:339

___

### FormStoreAppForm

Ƭ **FormStoreAppForm**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formId` | `number` |
| `groups` | `string`[] |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:308

___

### FormStoreStyles

Ƭ **FormStoreStyles**: [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:61

___

### FormsApp

Ƭ **FormsApp**: [`FormsListFormsApp`](../wiki/FormsAppsTypes#formslistformsapp) \| [`SolutionsApp`](../wiki/FormsAppsTypes#solutionsapp) \| [`TilesFormsApp`](../wiki/FormsAppsTypes#tilesformsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:345

___

### FormsAppBaseMenuItem

Ƭ **FormsAppBaseMenuItem**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `icon` | `string` | Icon to be used for the menu item |
| `label` | `string` | Label for the menu item |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:5

___

### FormsAppConfiguration

Ƭ **FormsAppConfiguration**<`T`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles) = [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles) |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `abnLookupAuthenticationGuid?` | `string` | - |
| `accountAttachmentRetentionInDays?` | `number` | - |
| `formsAppEnvironmentId` | `number` | - |
| `formsAppId` | `number` | - |
| `formsAttachmentRetention?` | { `days`: `number` ; `formId`: `number`  }[] | - |
| `formsHostname` | `string` | - |
| `formsOAuthClientId` | `string` \| [`NoU`](../wiki/MiscTypes#nou) | - |
| `isAppUserSignUpEnabled` | `boolean` | - |
| `isClientLoggingEnabled` | `boolean` | - |
| `isDraftsEnabled` | `boolean` | - |
| `isGoogleLoginSupported` | `boolean` | - |
| `isTrialExpired` | `boolean` | - |
| `locale` | `string` | - |
| `logoutRedirectUrl?` | `string` | - |
| `organisationId` | `string` | - |
| `pwaSettings` | [`FormsAppPWASettings`](../wiki/FormsAppsTypes#formsapppwasettings) \| [`NoU`](../wiki/MiscTypes#nou) | - |
| `recaptchaPublicKey` | `string` | - |
| `samlIdentityProviderName` | `string` \| [`NoU`](../wiki/MiscTypes#nou) | - |
| `styles` | `T` | - |
| `type` | [`FormsApp`](../wiki/FormsAppsTypes#formsapp)[``"type"``] | Type of the forms app. |
| `tz` | `string` | - |
| `volunteers` | { `categories`: [`VolunteersFormsApp`](../wiki/FormsAppsTypes#volunteersformsapp)[``"categories"``] ; `waiverUrl`: [`VolunteersFormsApp`](../wiki/FormsAppsTypes#volunteersformsapp)[``"waiverUrl"``]  } \| `undefined` | - |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:411

___

### FormsAppContainerMenuItem

Ƭ **FormsAppContainerMenuItem**: [`FormsAppBaseMenuItem`](../wiki/FormsAppsTypes#formsappbasemenuitem) & { `formIds`: `number`[] ; `type`: ``"CONTAINER"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:21

___

### FormsAppFormMenuItem

Ƭ **FormsAppFormMenuItem**: [`FormsAppBaseMenuItem`](../wiki/FormsAppsTypes#formsappbasemenuitem) & { `formId`: `number` ; `type`: ``"FORM"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:28

___

### FormsAppHostnameConfiguration

Ƭ **FormsAppHostnameConfiguration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `acm` | { `certificateArn`: `string` ; `dnsValidation`: { `name`: `string` ; `type`: `string` ; `value`: `string`  }  } |
| `acm.certificateArn` | `string` |
| `acm.dnsValidation` | { `name`: `string` ; `type`: `string` ; `value`: `string`  } |
| `acm.dnsValidation.name` | `string` |
| `acm.dnsValidation.type` | `string` |
| `acm.dnsValidation.value` | `string` |
| `cloudFront` | ``null`` \| { `distributionDomain`: `string` ; `distributionId`: `string`  } |
| `createdAt` | `string` |
| `formsAppId` | `number` |
| `updatedAt` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:203

___

### FormsAppHrefMenuItem

Ƭ **FormsAppHrefMenuItem**: [`FormsAppBaseMenuItem`](../wiki/FormsAppsTypes#formsappbasemenuitem) & { `href`: `string` ; `type`: ``"HREF"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:35

___

### FormsAppMenuItem

Ƭ **FormsAppMenuItem**: [`FormsAppHrefMenuItem`](../wiki/FormsAppsTypes#formsapphrefmenuitem) \| [`FormsAppContainerMenuItem`](../wiki/FormsAppsTypes#formsappcontainermenuitem) \| [`FormsAppFormMenuItem`](../wiki/FormsAppsTypes#formsappformmenuitem) \| [`FormsAppScreenMenuItem`](../wiki/FormsAppsTypes#formsappscreenmenuitem)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:42

___

### FormsAppPWASettings

Ƭ **FormsAppPWASettings**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `appleTouchStartupImages?` | [`AppleTouchStartupImage`](../wiki/FormsAppsTypes#appletouchstartupimage)[] | - |
| `homeScreenIconUrl?` | `string` | The absolute URL to the app icon that is displayed when installed as a progressive web app on mobile devices |
| `homeScreenName?` | `string` | The text beneath the app icon when installed as a progressive web app on mobile devices |
| `splashScreenName?` | `string` | The text on the splash screen when installed as a progressive web app on mobile devices |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:221

___

### FormsAppScreenMenuItem

Ƭ **FormsAppScreenMenuItem**: [`FormsAppBaseMenuItem`](../wiki/FormsAppsTypes#formsappbasemenuitem) & { `isDefault`: `boolean` ; `isHidden`: `boolean` ; `type`: ``"FORMS_LIST"`` \| ``"JOBS"`` \| ``"DRAFTS"`` \| ``"PENDING_SUBMISSIONS"`` \| ``"PROFILE"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:12

___

### FormsAppSendingAddress

Ƭ **FormsAppSendingAddress**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createdAt` | `string` |
| `emailAddress` | `string` |
| `emailName?` | `string` |
| `formsAppId` | `number` |
| `updatedAt` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:398

___

### FormsAppSendingAddressMailgun

Ƭ **FormsAppSendingAddressMailgun**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `type` | [`IntegrationMailGun`](../wiki/IntegrationTypes#integrationmailgun)[``"type"``] |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:389

___

### FormsAppSendingAddressResponse

Ƭ **FormsAppSendingAddressResponse**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formsAppSendingAddress?` | [`FormsAppSendingAddress`](../wiki/FormsAppsTypes#formsappsendingaddress) |
| `integration` | [`FormsAppSendingAddressSES`](../wiki/FormsAppsTypes#formsappsendingaddressses) \| [`FormsAppSendingAddressMailgun`](../wiki/FormsAppsTypes#formsappsendingaddressmailgun) |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:406

___

### FormsAppSendingAddressSES

Ƭ **FormsAppSendingAddressSES**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `isEmailVerified` | `boolean` |
| `type` | ``"SES"`` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:393

___

### FormsAppUser

Ƭ **FormsAppUser**: [`FormsAppUserBase`](../wiki/FormsAppsTypes#formsappuserbase) & { `createdAt`: `string` ; `id`: `number` ; `isMfaEnabled?`: `boolean` ; `temporaryPasswordExpiry?`: `string` ; `updatedAt`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:365

___

### FormsAppUserBase

Ƭ **FormsAppUserBase**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `email` | `string` |
| `firstName?` | `string` |
| `formsAppId` | `number` |
| `groups` | `string`[] |
| `lastName?` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:352

___

### FormsAppUserSubscription

Ƭ **FormsAppUserSubscription**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `createdAt` | `Date` |
| `emailSubscriptions?` | [`EmailSubscription`](../wiki/FormsAppsTypes#emailsubscription) |
| `formsAppId` | `number` |
| `pushSubscriptions?` | [`PushSubscription`](../wiki/FormsAppsTypes#pushsubscription)[] |
| `updatedAt` | `Date` |
| `username` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:447

___

### FormsAppsDraft

Ƭ **FormsAppsDraft**: { `createdAt`: `string` ; `updatedAt`: `string`  } & [`BaseFormsAppsDraft`](../wiki/FormsAppsTypes#baseformsappsdraft)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:384

___

### FormsListFormsApp

Ƭ **FormsListFormsApp**: [`NewFormsListFormsApp`](../wiki/FormsAppsTypes#newformslistformsapp) & [`_FormsApp`](../wiki/FormsAppsTypes#_formsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:335

___

### FormsListStyles

Ƭ **FormsListStyles**: [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles) & { `buttons?`: { `cancel?`: { `icon?`: `string` ; `label?`: `string`  } ; `cancelPromptNo?`: { `icon?`: `string` ; `label?`: `string`  } ; `cancelPromptYes?`: { `icon?`: `string` ; `label?`: `string`  } ; `saveDraft?`: { `icon?`: `string` ; `label?`: `string`  } ; `submit?`: { `icon?`: `string` ; `label?`: `string`  }  } ; `logoUrl?`: `string` ; `menuItems`: [`FormsAppMenuItem`](../wiki/FormsAppsTypes#formsappmenuitem)[]  }

For Forms Apps of type `TILES` ContainerMenuItem, FormMenuItem and
HrefMenuItem can be used in the `menuItems` array, as well as ScreenMenuItem
excluding the `FORMS_LIST` type.

Form Forms Apps of type `FORMS_LIST` only ScreenMenuItem and HrefMenuItem can
be used in the `menuItems` array.

## Examples

### Forms List Apps

```json
{
  "foregroundColour": "#454545",
  "highlightColour": "#676767",
  "contrastColour": "#FFFFFF",
  "customCss": ".ob-form { background-color: red; }",
  "logoUrl": "https://my-website.com/logo.png",
  "menuItems": [
    {
      "label": "Profile",
      "icon": "person",
      "type": "PROFILE",
      "isHidden": false,
      "isDefault": true
    },
    {
      "label": "Google",
      "icon": "search",
      "type": "HREF",
      "href": "https://google.com"
    }
  ]
}
```

### Container Apps

```json
{
  "foregroundColour": "#454545",
  "highlightColour": "#676767",
  "contrastColour": "#FFFFFF",
  "customCss": ".ob-form { background-color: red; }",
  "logoUrl": "https://my-website.com/logo.png",
  "menuItems": [
    {
      "label": "Forms",
      "icon": "dashboard",
      "type": "CONTAINER",
      "formIds": [1, 2, 3]
    },
    {
      "label": "Compliance Check",
      "icon": "search",
      "type": "FORM",
      "formId": 2
    },
    {
      "label": "Google",
      "icon": "search",
      "type": "HREF",
      "href": "https://google.com"
    }
  ]
}
```

### Volunteer Apps

```json
{
  "foregroundColour": "#454545",
  "highlightColour": "#676767",
  "contrastColour": "#FFFFFF",
  "customCss": ".ob-form { background-color: red; }",
  "logoUrl": "https://my-website.com/logo.png"
}
```

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:154

___

### NewApprovalsApp

Ƭ **NewApprovalsApp**: [`_NewFormsApp`](../wiki/FormsAppsTypes#_newformsapp) & { `styles`: [`ApprovalsStyles`](../wiki/FormsAppsTypes#approvalsstyles) ; `type`: ``"APPROVALS"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:303

___

### NewFormStoreApp

Ƭ **NewFormStoreApp**: [`_NewFormsApp`](../wiki/FormsAppsTypes#_newformsapp) & { `forms`: [`FormStoreAppForm`](../wiki/FormsAppsTypes#formstoreappform)[] ; `styles`: [`FormStoreStyles`](../wiki/FormsAppsTypes#formstorestyles) ; `type`: ``"FORM_STORE"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:313

___

### NewFormsApp

Ƭ **NewFormsApp**: [`NewFormsListFormsApp`](../wiki/FormsAppsTypes#newformslistformsapp) \| [`NewVolunteersFormsApp`](../wiki/FormsAppsTypes#newvolunteersformsapp) \| [`NewTilesFormsApp`](../wiki/FormsAppsTypes#newtilesformsapp) \| [`NewApprovalsApp`](../wiki/FormsAppsTypes#newapprovalsapp) \| [`NewFormStoreApp`](../wiki/FormsAppsTypes#newformstoreapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:319

___

### NewFormsAppUser

Ƭ **NewFormsAppUser**: [`FormsAppUserBase`](../wiki/FormsAppsTypes#formsappuserbase) & { `generatePassword`: `boolean` ; `welcomeEmailParameters?`: `unknown`  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:360

___

### NewFormsAppsDraft

Ƭ **NewFormsAppsDraft**: [`BaseFormsAppsDraft`](../wiki/FormsAppsTypes#baseformsappsdraft) & { `createdAt?`: `string` ; `updatedAt?`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:379

___

### NewFormsListFormsApp

Ƭ **NewFormsListFormsApp**: [`_NewFormsApp`](../wiki/FormsAppsTypes#_newformsapp) & { `formIds`: `number`[] ; `slug`: `string` ; `styles`: [`FormsListStyles`](../wiki/FormsAppsTypes#formsliststyles) ; `type`: ``"FORMS_LIST"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:284

___

### NewTilesFormsApp

Ƭ **NewTilesFormsApp**: [`_NewFormsApp`](../wiki/FormsAppsTypes#_newformsapp) & { `slug`: `string` ; `styles`: [`TilesStyles`](../wiki/FormsAppsTypes#tilesstyles) ; `type`: ``"TILES"``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:296

___

### NewVolunteersFormsApp

Ƭ **NewVolunteersFormsApp**: [`_NewFormsApp`](../wiki/FormsAppsTypes#_newformsapp) & { `categories`: { `label`: `string`  }[] ; `styles`: [`VolunteersStyles`](../wiki/FormsAppsTypes#volunteersstyles) ; `type`: ``"VOLUNTEERS"`` ; `waiverUrl`: `string` \| ``null``  }

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:277

___

### OrganisationAppUser

Ƭ **OrganisationAppUser**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `email` | `string` |
| `formsAppIds` | `number`[] |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:347

___

### PushSubscription

Ƭ **PushSubscription**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `expirationTime` | `string` \| ``null`` |
| `keys` | { `auth`: `string` ; `p256dh`: `string`  } |
| `keys.auth` | `string` |
| `keys.p256dh` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:456

___

### SolutionsApp

Ƭ **SolutionsApp**: [`VolunteersFormsApp`](../wiki/FormsAppsTypes#volunteersformsapp) \| [`ApprovalsApp`](../wiki/FormsAppsTypes#approvalsapp) \| [`FormStoreApp`](../wiki/FormsAppsTypes#formstoreapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:343

___

### TilesFormsApp

Ƭ **TilesFormsApp**: [`NewTilesFormsApp`](../wiki/FormsAppsTypes#newtilesformsapp) & [`_FormsApp`](../wiki/FormsAppsTypes#_formsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:341

___

### TilesStyles

Ƭ **TilesStyles**: [`FormsListStyles`](../wiki/FormsAppsTypes#formsliststyles)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:192

___

### VolunteersFormsApp

Ƭ **VolunteersFormsApp**: [`NewVolunteersFormsApp`](../wiki/FormsAppsTypes#newvolunteersformsapp) & [`_FormsApp`](../wiki/FormsAppsTypes#_formsapp)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:337

___

### VolunteersStyles

Ƭ **VolunteersStyles**: [`BaseFormsAppStyles`](../wiki/FormsAppsTypes#baseformsappstyles)

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:59

___

### \_FormsApp

Ƭ **\_FormsApp**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `createdAt` | `string` | The time the forms app was created, represented by an ISO date |
| `id` | `number` | Identifier of the forms app |
| `updatedAt` | `string` | The time the forms app was last updated, represented by an ISO date |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:326

___

### \_NewFormsApp

Ƭ **\_NewFormsApp**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description?` | `string` | - |
| `enableAppUserSignup` | `boolean` | - |
| `enableSamlIdentityProviderLogout?` | `boolean` | - |
| `formsAppEnvironmentId` | `number` | The exact forms app environment identifier the forms app is associated with |
| `hasSamlIdentityProvider` | `boolean` | True when using a SAML identity provider |
| `hostname` | `string` | - |
| `isClientLoggingEnabled` | `boolean` | - |
| `name` | `string` | Name of the forms app |
| `notificationEmailAddresses` | `string`[] | Array of emails addresses to be notified when an error occurs in processing submission events |
| `oAuthClientId` | `string` \| [`NoU`](../wiki/MiscTypes#nou) | The identifier of the OAuth Client for the forms app |
| `organisationId` | `string` | The exact organisation identifier the forms app is associated with |
| `pwaSettings` | [`FormsAppPWASettings`](../wiki/FormsAppsTypes#formsapppwasettings) | Forms App progressive web app setting |
| `recaptchaIntegrationDomainId?` | `string` | The id of the recaptcha integration to be used |
| `welcomeEmail?` | { `body`: `string` \| `void` ; `subject`: `string` \| `void`  } | Forms App custom welcome email properties |
| `welcomeEmail.body` | `string` \| `void` | A [mustache](http://mustache.github.io/#demo) template to use when sending welcome emails to new app users. |
| `welcomeEmail.subject` | `string` \| `void` | The subject to use when sending welcome emails to new app users |

#### Defined in

node_modules/@oneblink/types/typescript/formsApps.d.ts:240
