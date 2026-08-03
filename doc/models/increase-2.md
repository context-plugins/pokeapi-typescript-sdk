
# Increase 2

*This model accepts additional fields of type unknown.*

## Structure

`Increase2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Increase2 } from 'pok-apilib';

const increase2: Increase2 = {
  name: 'lonely',
  url: 'https://pokeapi.co/api/v2/nature/6/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

