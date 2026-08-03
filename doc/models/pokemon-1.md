
# Pokemon 1

*This model accepts additional fields of type unknown.*

## Structure

`Pokemon1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Pokemon1 } from 'pok-apilib';

const pokemon1: Pokemon1 = {
  name: 'gloom',
  url: 'https://pokeapi.co/api/v2/pokemon/44/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

