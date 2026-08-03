
# Move Change

*This model accepts additional fields of type unknown.*

## Structure

`MoveChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accuracy` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `power` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `pp` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `effectChance` | `number` | Required | - |
| `effectEntries` | [`EffectEntry[]`](../../doc/models/effect-entry.md) | Required, Read-only | - |
| `type` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveChange } from 'pok-apilib';

const moveChange: MoveChange = {
  effectChance: 122,
  effectEntries: [
    {
      effect: 'Inflicts regular damage.',
      shortEffect: 'Inflicts regular damage with no additional effect.',
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  type: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionGroup: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  accuracy: 112,
  power: 122,
  pp: 194,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

