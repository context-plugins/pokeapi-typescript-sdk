
# Nature Detail

*This model accepts additional fields of type unknown.*

## Structure

`NatureDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `decreasedStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - |
| `increasedStat` | [`StatSummary`](../../doc/models/stat-summary.md) | Required | - |
| `likesFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required | - |
| `hatesFlavor` | [`BerryFlavorSummary`](../../doc/models/berry-flavor-summary.md) | Required | - |
| `berries` | [`BerrySummary[]`](../../doc/models/berry-summary.md) | Required, Read-only | - |
| `pokeathlonStatChanges` | [`PokeathlonStatChange[]`](../../doc/models/pokeathlon-stat-change.md) | Required, Read-only | - |
| `moveBattleStylePreferences` | [`NatureBattleStylePreference[]`](../../doc/models/nature-battle-style-preference.md) | Required, Read-only | - |
| `names` | [`NatureName[]`](../../doc/models/nature-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { NatureDetail } from 'pok-apilib';

const natureDetail: NatureDetail = {
  id: 100,
  name: 'name2',
  decreasedStat: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  increasedStat: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  likesFlavor: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  hatesFlavor: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  berries: [
    {
      name: 'name6',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  pokeathlonStatChanges: [
    {
      maxChange: 1,
      pokeathlonStat: {
        name: 'power',
        url: 'https://pokeapi.co/api/v2/pokeathlon-stat/2/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  moveBattleStylePreferences: [
    {
      lowHpPreference: 0,
      highHpPreference: 224,
      moveBattleStyle: {
        name: 'name6',
        url: 'url0',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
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
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

