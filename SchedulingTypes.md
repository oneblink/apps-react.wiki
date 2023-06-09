# Namespace: SchedulingTypes

## Table of contents

### Type Aliases

- [NewSchedulingBooking](../wiki/SchedulingTypes#newschedulingbooking)
- [SchedulingBooking](../wiki/SchedulingTypes#schedulingbooking)

## Type Aliases

### NewSchedulingBooking

Ƭ **NewSchedulingBooking**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `formId` | `number` |
| `nylasSchedulingPageId` | `number` |
| `schedulingCancelUrl` | `string` |
| `schedulingReceiptUrl` | `string` |
| `submissionId` | `string` |

#### Defined in

node_modules/@oneblink/types/typescript/scheduling.d.ts:1

___

### SchedulingBooking

Ƭ **SchedulingBooking**: [`NewSchedulingBooking`](../wiki/SchedulingTypes#newschedulingbooking) & { `cancelledReason?`: `string` ; `createdAt?`: `string` ; `emailAddress?`: `string` ; `endTime?`: `number` ; `location?`: `string` ; `name?`: `string` ; `nylasCalendarId?`: `string` ; `nylasEditHash?`: `string` ; `nylasProposedEventId?`: `string` ; `previousEndTime?`: `number` ; `previousStartTime?`: `number` ; `startTime?`: `number` ; `timezone?`: `string` ; `updatedAt?`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/scheduling.d.ts:9
