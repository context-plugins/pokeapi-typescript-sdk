
# Evolution Chain Detail

*This model accepts additional fields of type unknown.*

## Structure

`EvolutionChainDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `babyTriggerItem` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - |
| `chain` | [`Chain`](../../doc/models/chain.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolutionChainDetail } from 'pok-apilib';

const evolutionChainDetail: EvolutionChainDetail = {
  id: 78,
  babyTriggerItem: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  chain: {
    evolutionDetails: [
      { 'key1': 'val1', 'key2': 'val2' },
      { 'key1': 'val1', 'key2': 'val2' }
    ],
    evolvesTo: [
      {
        evolutionDetails: [
          {
            versionGroup: {
              name: '1',
              url: 'url6',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            isDefault: false,
            gender: {
              name: '1',
              url: 'url0',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            heldItem: {
              name: '1',
              url: 'url6',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            item: {
              name: '1',
              url: 'url6',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            knownMove: { 'key1': 'val1', 'key2': 'val2' },
            knownMoveType: { 'key1': 'val1', 'key2': 'val2' },
            location: {
              name: 'name4',
              url: 'url8',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            minAffection: 94,
            minBeauty: 238,
            minDamageTaken: 124,
            minHappiness: 50,
            minLevel: 114,
            minMoveCount: 216,
            minSteps: 94,
            nearSpecialRock: false,
            needsMultiplayer: false,
            needsOverworldRain: false,
            partySpecies: 'party_species4',
            partyType: 'party_type8',
            relativePhysicalStats: 'relative_physical_stats4',
            timeOfDay: 'time_of_day0',
            tradeSpecies: 'trade_species2',
            trigger: {
              name: 'name8',
              url: 'url2',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            turnUpsideDown: false,
            usedMove: { 'key1': 'val1', 'key2': 'val2' },
            region: {
              name: 'name6',
              url: 'url0',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            baseForm: {
              name: 'name8',
              url: 'url2',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            evolvedForm: {
              name: 'name0',
              url: 'url4',
              additionalProperties: {
                'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
              },
            },
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        isBaby: false,
        species: {
          name: 'happiny',
          url: 'https://pokeapi.co/api/v2/pokemon-species/440/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        },
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    isBaby: false,
    species: {
      name: 'happiny',
      url: 'https://pokeapi.co/api/v2/pokemon-species/440/',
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
};
```

