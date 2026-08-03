
# Condition Values

*This model accepts additional fields of type unknown.*

## Structure

`ConditionValues`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ConditionValues } from 'pok-apilib';

const conditionValues: ConditionValues = {
  name: 'slot2-sapphire',
  url: 'https://pokeapi.co/api/v2/encounter-condition-value/10/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

