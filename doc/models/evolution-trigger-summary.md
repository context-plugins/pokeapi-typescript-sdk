
# Evolution Trigger Summary

*This model accepts additional fields of type unknown.*

## Structure

`EvolutionTriggerSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolutionTriggerSummary } from 'pok-apilib';

const evolutionTriggerSummary: EvolutionTriggerSummary = {
  name: 'name0',
  url: 'url4',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

