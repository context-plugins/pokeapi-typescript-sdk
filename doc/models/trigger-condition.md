
# Trigger Condition

*This model accepts additional fields of type unknown.*

## Structure

`TriggerCondition`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `trigger` | `string` | Required | - |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { TriggerCondition } from 'pok-apilib';

const triggerCondition: TriggerCondition = {
  trigger: 'held-item',
  name: 'venusaurite',
  url: 'https://pokeapi.co/api/v2/item/698/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

