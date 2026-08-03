
# Pokemon

*This model accepts additional fields of type unknown.*

## Structure

`Pokemon`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isHidden` | `boolean` | Required | - |
| `slot` | `number` | Required | - |
| `pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Pokemon } from 'pok-apilib';

const pokemon: Pokemon = {
  isHidden: false,
  slot: 3,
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

