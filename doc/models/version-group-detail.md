
# Version Group Detail

*This model accepts additional fields of type unknown.*

## Structure

`VersionGroupDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `order` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `moveLearnMethods` | [`MoveLearnMethod[]`](../../doc/models/move-learn-method.md) | Required, Read-only | - |
| `pokedexes` | [`Pokedex[]`](../../doc/models/pokedex.md) | Required, Read-only | - |
| `regions` | [`Region[]`](../../doc/models/region.md) | Required, Read-only | - |
| `versions` | [`VersionSummary[]`](../../doc/models/version-summary.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionGroupDetail } from 'pok-apilib';

const versionGroupDetail: VersionGroupDetail = {
  id: 112,
  name: 'name6',
  generation: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  moveLearnMethods: [
    {
      name: 'level-up',
      url: 'https://pokeapi.co/api/v2/move-learn-method/1/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  pokedexes: [
    {
      name: 'kanto',
      url: 'https://pokeapi.co/api/v2/pokedex/2/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  regions: [
    {
      name: 'name0',
      url: 'url4',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  versions: [
    {
      name: 'name0',
      url: 'url4',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  order: 32,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

