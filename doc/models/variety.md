
# Variety

*This model accepts additional fields of type unknown.*

## Structure

`Variety`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isDefault` | `boolean` | Required | - |
| `pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Variety } from 'pok-apilib';

const variety: Variety = {
  isDefault: false,
  pokemon: {
    name: 'gloom',
    url: 'https://pokeapi.co/api/v2/pokemon/44/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

