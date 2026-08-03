
# Encounter Condition Value Detail

*This model accepts additional fields of type unknown.*

## Structure

`EncounterConditionValueDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `condition` | [`EncounterConditionSummary`](../../doc/models/encounter-condition-summary.md) | Required | - |
| `names` | [`EncounterConditionValueName[]`](../../doc/models/encounter-condition-value-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterConditionValueDetail } from 'pok-apilib';

const encounterConditionValueDetail: EncounterConditionValueDetail = {
  id: 130,
  name: 'name2',
  condition: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  names: [
    {
      name: 'name0',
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

