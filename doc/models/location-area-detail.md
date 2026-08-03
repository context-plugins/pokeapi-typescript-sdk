
# Location Area Detail

*This model accepts additional fields of type unknown.*

## Structure

`LocationAreaDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `gameIndex` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `encounterMethodRates` | [`EncounterMethodRate[]`](../../doc/models/encounter-method-rate.md) | Required, Read-only | - |
| `location` | [`LocationSummary`](../../doc/models/location-summary.md) | Required | - |
| `names` | [`LocationAreaName[]`](../../doc/models/location-area-name.md) | Required, Read-only | - |
| `pokemonEncounters` | [`PokemonEncounter[]`](../../doc/models/pokemon-encounter.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LocationAreaDetail } from 'pok-apilib';

const locationAreaDetail: LocationAreaDetail = {
  id: 70,
  name: 'name8',
  gameIndex: 0,
  encounterMethodRates: [
    {
      encounterMethod: {
        name: 'old-rod',
        url: 'https://pokeapi.co/api/v2/encounter-method/2/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionDetails: [
        {
          rate: 5,
          version: {
            name: 'ruby',
            url: 'https://pokeapi.co/api/v2/version/7/',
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
    }
  ],
  location: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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
  pokemonEncounters: [
    {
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
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

