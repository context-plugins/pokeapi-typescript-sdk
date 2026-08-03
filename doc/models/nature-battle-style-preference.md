
# Nature Battle Style Preference

*This model accepts additional fields of type unknown.*

## Structure

`NatureBattleStylePreference`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lowHpPreference` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `highHpPreference` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `moveBattleStyle` | [`MoveBattleStyleSummary`](../../doc/models/move-battle-style-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { NatureBattleStylePreference } from 'pok-apilib';

const natureBattleStylePreference: NatureBattleStylePreference = {
  lowHpPreference: 112,
  highHpPreference: 80,
  moveBattleStyle: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

