
# Pokedex Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokedexDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `isMainSeries` | `boolean \| undefined` | Optional | - |
| `descriptions` | [`PokedexDescription[]`](../../doc/models/pokedex-description.md) | Required, Read-only | - |
| `names` | [`PokedexName[]`](../../doc/models/pokedex-name.md) | Required, Read-only | - |
| `pokemonEntries` | [`PokemonEntry[]`](../../doc/models/pokemon-entry.md) | Required, Read-only | - |
| `region` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - |
| `versionGroups` | [`VersionGroup[]`](../../doc/models/version-group.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokedexDetail } from 'pok-apilib';

const pokedexDetail: PokedexDetail = {
  id: 226,
  name: 'name8',
  descriptions: [
    {
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      description: 'description8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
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
  pokemonEntries: [
    {
      entryNumber: 1,
      pokemonSpecies: {
        name: 'bulbasaur',
        url: 'https://pokeapi.co/api/v2/pokemon-species/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  region: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionGroups: [
    {
      name: '1',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  isMainSeries: false,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

