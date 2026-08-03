
# Generation Detail

*This model accepts additional fields of type unknown.*

## Structure

`GenerationDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `abilities` | [`AbilitySummary[]`](../../doc/models/ability-summary.md) | Required, Read-only | - |
| `mainRegion` | [`RegionSummary`](../../doc/models/region-summary.md) | Required | - |
| `moves` | [`MoveSummary[]`](../../doc/models/move-summary.md) | Required, Read-only | - |
| `names` | [`GenerationName[]`](../../doc/models/generation-name.md) | Required, Read-only | - |
| `pokemonSpecies` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required, Read-only | - |
| `types` | [`TypeSummary[]`](../../doc/models/type-summary.md) | Required, Read-only | - |
| `versionGroups` | [`VersionGroupSummary[]`](../../doc/models/version-group-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { GenerationDetail } from 'pok-apilib';

const generationDetail: GenerationDetail = {
  id: 92,
  name: 'name4',
  abilities: [
    {
      name: 'name0',
      url: 'url4',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  mainRegion: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  moves: [
    {
      name: 'name4',
      url: 'url8',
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
  pokemonSpecies: [
    {
      name: 'name4',
      url: 'url8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  types: [
    {
      name: 'name6',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  versionGroups: [
    {
      name: 'name6',
      url: 'url0',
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

