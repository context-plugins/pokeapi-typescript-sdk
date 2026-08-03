
# Ability Change

*This model accepts additional fields of type unknown.*

## Structure

`AbilityChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `effectEntries` | [`AbilityChangeEffectText[]`](../../doc/models/ability-change-effect-text.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AbilityChange } from 'pok-apilib';

const abilityChange: AbilityChange = {
  versionGroup: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  effectEntries: [
    {
      effect: 'effect8',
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
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

