
# Pokemon Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `baseExperience` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `height` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `isDefault` | `boolean \| undefined` | Optional | - |
| `order` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `weight` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `abilities` | [`Ability[]`](../../doc/models/ability.md) | Required, Read-only | - |
| `pastAbilities` | [`PastAbility[]`](../../doc/models/past-ability.md) | Required, Read-only | - |
| `forms` | [`PokemonFormSummary[]`](../../doc/models/pokemon-form-summary.md) | Required, Read-only | - |
| `gameIndices` | [`PokemonGameIndex[]`](../../doc/models/pokemon-game-index.md) | Required, Read-only | - |
| `heldItems` | [`HeldItem1[]`](../../doc/models/held-item-1.md) | Required, Read-only | - |
| `locationAreaEncounters` | `string` | Required, Read-only | - |
| `moves` | [`Move2[]`](../../doc/models/move-2.md) | Required, Read-only | - |
| `species` | [`PokemonSpeciesSummary`](../../doc/models/pokemon-species-summary.md) | Required | - |
| `sprites` | [`Sprites1`](../../doc/models/sprites-1.md) | Required, Read-only | - |
| `cries` | [`Cries`](../../doc/models/cries.md) | Required, Read-only | - |
| `stats` | [`PokemonStat[]`](../../doc/models/pokemon-stat.md) | Required, Read-only | - |
| `pastStats` | [`PastStat[]`](../../doc/models/past-stat.md) | Required, Read-only | - |
| `types` | [`Type[]`](../../doc/models/type.md) | Required, Read-only | - |
| `pastTypes` | [`PastType[]`](../../doc/models/past-type.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonDetail } from 'pok-apilib';

const pokemonDetail: PokemonDetail = {
  id: 248,
  name: 'name0',
  abilities: [
    {
      ability: {
        name: 'sand-veil',
        url: 'https://pokeapi.co/api/v2/ability/8/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      isHidden: false,
      slot: 1,
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  pastAbilities: [
    {
      abilities: [
        {
          ability: {
            name: 'sand-veil',
            url: 'https://pokeapi.co/api/v2/ability/8/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          },
          isHidden: false,
          slot: 1,
          additionalProperties: {
            'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
          },
        }
      ],
      generation: {
        name: 'generation-vi',
        url: 'https://pokeapi.co/api/v2/generation/6/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  forms: [
    {
      name: 'name2',
      url: 'url6',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  gameIndices: [
    {
      gameIndex: 32,
      version: {
        name: 'name4',
        url: 'url8',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  heldItems: [
    {
      item: {
        name: '1',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionDetails: [
        {
          rarity: 5,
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
  locationAreaEncounters: 'https://pokeapi.co/api/v2/pokemon/1/encounters',
  moves: [
    {
      move: {
        name: 'thunder-punch',
        url: 'https://pokeapi.co/api/v2/move/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionGroupDetails: [
        {
          levelLearnedAt: 1,
          moveLearnMethod: {
            name: 'level-up',
            url: 'https://pokeapi.co/api/v2/move-learn-method/1/',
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
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  species: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  sprites: {
    frontDefault: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png',
    additionalProperties: {
      'back_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/1.png',
      'back_female': 'Sprites1_additionalProperties9',
      'back_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/1.png',
      'back_shiny_female': 'Sprites1_additionalProperties1',
      'front_female': 'Sprites1_additionalProperties2',
      'front_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/1.png',
      'front_shiny_female': 'Sprites1_additionalProperties4'
    },
  },
  cries: {
    latest: 'https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/50.ogg',
    legacy: 'https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/legacy/50.ogg',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  stats: [
    {
      baseStat: 120,
      effort: 112,
      stat: {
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
  pastStats: [
    {
      generation: {
        name: 'generation-vi',
        url: 'https://pokeapi.co/api/v2/generation/6/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      stats: [
        {
          baseStat: 45,
          effort: 0,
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
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  types: [
    {
      slot: 1,
      type: {
        name: 'ghost',
        url: 'https://pokeapi.co/api/v2/type/8/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  pastTypes: [
    {
      generation: {
        name: 'generation-vi',
        url: 'https://pokeapi.co/api/v2/generation/6/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      types: [
        {
          slot: 1,
          type: {
            name: 'ghost',
            url: 'https://pokeapi.co/api/v2/type/8/',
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
  baseExperience: 42,
  height: 240,
  isDefault: false,
  order: 152,
  weight: 124,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

