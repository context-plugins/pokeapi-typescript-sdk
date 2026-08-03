
# Evolution Trigger Detail

*This model accepts additional fields of type unknown.*

## Structure

`EvolutionTriggerDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`EvolutionTriggerName[]`](../../doc/models/evolution-trigger-name.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpecy1[]`](../../doc/models/pokemon-specy-1.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolutionTriggerDetail } from 'pok-apilib';

const evolutionTriggerDetail: EvolutionTriggerDetail = {
  id: 232,
  name: 'name4',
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
      name: 'ivysaur',
      url: 'https://pokeapi.co/api/v2/pokemon-species/2/',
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

