
# Api V2 Pokemon Encounters Response

*This model accepts additional fields of type unknown.*

## Structure

`ApiV2PokemonEncountersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationArea` | [`LocationArea`](../../doc/models/location-area.md) | Required | - |
| `versionDetails` | [`VersionDetail4[]`](../../doc/models/version-detail-4.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ApiV2PokemonEncountersResponse } from 'pok-apilib';

const apiV2PokemonEncountersResponse: ApiV2PokemonEncountersResponse = {
  locationArea: {
    name: 'cerulean-city-area',
    url: 'https://pokeapi.co/api/v2/location-area/281/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionDetails: [
    {
      encounterDetails: [
        {
          chance: 100,
          conditionValues: [
            {
              name: 'slot2-sapphire',
              url: 'https://pokeapi.co/api/v2/encounter-condition-value/10/',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            }
          ],
          maxLevel: 10,
          method: {
            name: 'surf',
            url: 'https://pokeapi.co/api/v2/encounter-method/5/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          },
          minLevel: 10,
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      maxChance: 100,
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
};
```

