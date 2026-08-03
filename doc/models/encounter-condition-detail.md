
# Encounter Condition Detail

*This model accepts additional fields of type unknown.*

## Structure

`EncounterConditionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `values` | [`EncounterConditionValueSummary[]`](../../doc/models/encounter-condition-value-summary.md) | Required, Read-only | - |
| `names` | [`EncounterConditionName[]`](../../doc/models/encounter-condition-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterConditionDetail } from 'pok-apilib';

const encounterConditionDetail: EncounterConditionDetail = {
  id: 240,
  name: 'name6',
  values: [
    {
      name: 'name0',
      url: 'url4',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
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

