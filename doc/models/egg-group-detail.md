
# Egg Group Detail

*This model accepts additional fields of type unknown.*

## Structure

`EggGroupDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`EggGroupName[]`](../../doc/models/egg-group-name.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpecy[]`](../../doc/models/pokemon-specy.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EggGroupDetail } from 'pok-apilib';

const eggGroupDetail: EggGroupDetail = {
  id: 70,
  name: 'name6',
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
  pokemonSpecies: [
    {
      name: 'bulbasaur',
      url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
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

