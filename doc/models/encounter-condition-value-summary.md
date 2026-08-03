
# Encounter Condition Value Summary

*This model accepts additional fields of type unknown.*

## Structure

`EncounterConditionValueSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterConditionValueSummary } from 'pok-apilib';

const encounterConditionValueSummary: EncounterConditionValueSummary = {
  name: 'name4',
  url: 'url8',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

