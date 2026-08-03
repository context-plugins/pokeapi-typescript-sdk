
# Ability Effect Text

*This model accepts additional fields of type unknown.*

## Structure

`AbilityEffectText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effect` | `string` | Required | **Constraints**: *Maximum Length*: `6000` |
| `shortEffect` | `string` | Required | **Constraints**: *Maximum Length*: `300` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AbilityEffectText } from 'pok-apilib';

const abilityEffectText: AbilityEffectText = {
  effect: 'effect2',
  shortEffect: 'short_effect2',
  language: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

