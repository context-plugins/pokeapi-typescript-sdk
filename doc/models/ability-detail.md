
# Ability Detail

*This model accepts additional fields of type unknown.*

## Structure

`AbilityDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `isMainSeries` | `boolean \| undefined` | Optional | - |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `names` | [`AbilityName[]`](../../doc/models/ability-name.md) | Required, Read-only | - |
| `effectEntries` | [`AbilityEffectText[]`](../../doc/models/ability-effect-text.md) | Required, Read-only | - |
| `effectChanges` | [`AbilityChange[]`](../../doc/models/ability-change.md) | Required, Read-only | - |
| `flavorTextEntries` | [`AbilityFlavorText[]`](../../doc/models/ability-flavor-text.md) | Required, Read-only | - |
| `pokemon` | [`Pokemon[]`](../../doc/models/pokemon.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AbilityDetail } from 'pok-apilib';

const abilityDetail: AbilityDetail = {
  id: 82,
  name: 'name8',
  generation: {
    name: 'name0',
    url: 'url4',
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
  effectEntries: [
    {
      effect: 'effect8',
      shortEffect: 'short_effect8',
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
  effectChanges: [
    {
      versionGroup: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      effectEntries: [
        {
          effect: 'effect8',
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
    }
  ],
  flavorTextEntries: [
    {
      flavorText: 'flavor_text8',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionGroup: {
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
  pokemon: [
    {
      isHidden: false,
      slot: 3,
      pokemon: {
        name: 'gloom',
        url: 'https://pokeapi.co/api/v2/pokemon/44/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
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

