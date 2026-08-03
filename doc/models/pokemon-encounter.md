
# Pokemon Encounter

*This model accepts additional fields of type unknown.*

## Structure

`PokemonEncounter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - |
| `versionDetails` | [`VersionDetail2[]`](../../doc/models/version-detail-2.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonEncounter } from 'pok-apilib';

const pokemonEncounter: PokemonEncounter = {
  pokemon: {
    name: 'gloom',
    url: 'https://pokeapi.co/api/v2/pokemon/44/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionDetails: [
    {
      version: {
        name: 'ruby',
        url: 'https://pokeapi.co/api/v2/version/7/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      maxChance: 60,
      encounterDetails: {
        minLevel: 20,
        maxLevel: 30,
        chance: 60,
        method: {
          name: 'surf',
          url: 'https://pokeapi.co/api/v2/encounter-method/5/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        },
        conditionValues: {
          name: 'name0',
          url: 'url4',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        },
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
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

