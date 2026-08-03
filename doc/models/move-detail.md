
# Move Detail

*This model accepts additional fields of type unknown.*

## Structure

`MoveDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `accuracy` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `effectChance` | `number` | Required | - |
| `pp` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `priority` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `power` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `contestCombos` | [`ContestCombos`](../../doc/models/contest-combos.md) | Required, Read-only | - |
| `contestType` | [`ContestTypeSummary`](../../doc/models/contest-type-summary.md) | Required | - |
| `contestEffect` | [`ContestEffectSummary`](../../doc/models/contest-effect-summary.md) | Required | - |
| `damageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - |
| `effectEntries` | [`EffectEntry[]`](../../doc/models/effect-entry.md) | Required, Read-only | - |
| `effectChanges` | [`EffectChange[]`](../../doc/models/effect-change.md) | Required, Read-only | - |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `meta` | [`MoveMeta`](../../doc/models/move-meta.md) | Required, Read-only | - |
| `names` | [`MoveName[]`](../../doc/models/move-name.md) | Required, Read-only | - |
| `pastValues` | [`MoveChange[]`](../../doc/models/move-change.md) | Required, Read-only | - |
| `statChanges` | [`StatChange[]`](../../doc/models/stat-change.md) | Required, Read-only | - |
| `superContestEffect` | [`SuperContestEffectSummary`](../../doc/models/super-contest-effect-summary.md) | Required | - |
| `target` | [`MoveTargetSummary`](../../doc/models/move-target-summary.md) | Required | - |
| `type` | [`TypeSummary`](../../doc/models/type-summary.md) | Required | - |
| `machines` | [`Machine1[]`](../../doc/models/machine-1.md) | Required, Read-only | - |
| `flavorTextEntries` | [`MoveFlavorText[]`](../../doc/models/move-flavor-text.md) | Required, Read-only | - |
| `learnedByPokemon` | [`LearnedByPokemon[]`](../../doc/models/learned-by-pokemon.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveDetail } from 'pok-apilib';

const moveDetail: MoveDetail = {
  id: 54,
  name: 'name4',
  effectChance: 138,
  contestCombos: {
    normal: {
      useBefore: [
        {
          name: 'fire-punch',
          url: 'https://pokeapi.co/api/v2/move/7/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      useAfter: [
        {
          name: 'ice-punch',
          url: 'https://pokeapi.co/api/v2/move/8/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    mSuper: {
      useBefore: [
        {
          name: 'fire-punch',
          url: 'https://pokeapi.co/api/v2/move/7/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      useAfter: [
        {
          name: 'ice-punch',
          url: 'https://pokeapi.co/api/v2/move/8/',
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  contestType: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  contestEffect: {
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  damageClass: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  effectEntries: [
    {
      effect: 'Inflicts regular damage.',
      shortEffect: 'Inflicts regular damage with no additional effect.',
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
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
      effectEntries: [
        {
          effect: 'Hits Pokémon under the effects of dig and fly.',
          language: {
            name: 'en',
            url: 'https://pokeapi.co/api/v2/language/9/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          },
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      versionGroup: {
        name: '1',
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
  generation: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  meta: {
    ailment: {
      name: 'name2',
      url: 'url6',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    category: {
      name: 'name2',
      url: 'url6',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    },
    minHits: 38,
    maxHits: 176,
    minTurns: 142,
    maxTurns: 142,
    drain: 170,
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
  pastValues: [
    {
      effectChance: 28,
      effectEntries: [
        {
          effect: 'Inflicts regular damage.',
          shortEffect: 'Inflicts regular damage with no additional effect.',
          language: {
            name: 'en',
            url: 'https://pokeapi.co/api/v2/language/9/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          },
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      type: {
        name: 'name0',
        url: 'url4',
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
      accuracy: 18,
      power: 28,
      pp: 32,
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  statChanges: [
    {
      change: 2,
      stat: {
        name: 'attack',
        url: 'https://pokeapi.co/api/v2/stat/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  superContestEffect: {
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  target: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  type: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  machines: [
    {
      machine: {
        url: 'https://pokeapi.co/api/v2/machine/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionGroup: {
        name: '1',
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
  learnedByPokemon: [
    {
      name: 'clefairy',
      url: 'https://pokeapi.co/api/v2/pokemon/35/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  accuracy: 128,
  pp: 178,
  priority: 200,
  power: 118,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

