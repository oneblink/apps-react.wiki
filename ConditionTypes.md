# Namespace: ConditionTypes

## Table of contents

### Interfaces

- [ConditionalPredicateBase](../wiki/ConditionTypes.ConditionalPredicateBase)

### Type Aliases

- [ConditionalPredicate](../wiki/ConditionTypes#conditionalpredicate)
- [ConditionalPredicateBetween](../wiki/ConditionTypes#conditionalpredicatebetween)
- [ConditionalPredicateHasValue](../wiki/ConditionTypes#conditionalpredicatehasvalue)
- [ConditionalPredicateNumeric](../wiki/ConditionTypes#conditionalpredicatenumeric)
- [ConditionalPredicateOptions](../wiki/ConditionTypes#conditionalpredicateoptions)

## Type Aliases

### ConditionalPredicate

Ƭ **ConditionalPredicate**: [`ConditionalPredicateNumeric`](../wiki/ConditionTypes#conditionalpredicatenumeric) \| [`ConditionalPredicateOptions`](../wiki/ConditionTypes#conditionalpredicateoptions) \| [`ConditionalPredicateHasValue`](../wiki/ConditionTypes#conditionalpredicatehasvalue) \| [`ConditionalPredicateBetween`](../wiki/ConditionTypes#conditionalpredicatebetween)

#### Defined in

node_modules/@oneblink/types/typescript/conditions.d.ts:47

___

### ConditionalPredicateBetween

Ƭ **ConditionalPredicateBetween**: [`ConditionalPredicateBase`](../wiki/ConditionTypes.ConditionalPredicateBase) & { `max`: `number` ; `min`: `number` ; `type`: ``"BETWEEN"``  }

#### Defined in

node_modules/@oneblink/types/typescript/conditions.d.ts:40

___

### ConditionalPredicateHasValue

Ƭ **ConditionalPredicateHasValue**: [`ConditionalPredicateBase`](../wiki/ConditionTypes.ConditionalPredicateBase) & { `hasValue`: `boolean` ; `type`: ``"VALUE"``  }

#### Defined in

node_modules/@oneblink/types/typescript/conditions.d.ts:34

___

### ConditionalPredicateNumeric

Ƭ **ConditionalPredicateNumeric**: [`ConditionalPredicateBase`](../wiki/ConditionTypes.ConditionalPredicateBase) & { `operator`: ``"==="`` \| ``"!=="`` \| ``">"`` \| ``">="`` \| ``"<"`` \| ``"<="`` ; `type`: ``"NUMERIC"``  } & { `compareWith?`: ``"VALUE"`` ; `value`: `number`  } \| { `compareWith`: ``"ELEMENT"`` ; `value`: `string`  }

#### Defined in

node_modules/@oneblink/types/typescript/conditions.d.ts:6

___

### ConditionalPredicateOptions

Ƭ **ConditionalPredicateOptions**: [`ConditionalPredicateBase`](../wiki/ConditionTypes.ConditionalPredicateBase) & { `optionIds`: `string`[] ; `type`: ``"OPTIONS"``  }

#### Defined in

node_modules/@oneblink/types/typescript/conditions.d.ts:24
