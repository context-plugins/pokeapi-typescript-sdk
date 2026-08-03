
# Type Detail

Serializer for the Type resource

*This model accepts additional fields of type unknown.*

## Structure

`TypeDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `damageRelations` | [`DamageRelations`](../../doc/models/damage-relations.md) | Required, Read-only | - |
| `pastDamageRelations` | [`PastDamageRelation[]`](../../doc/models/past-damage-relation.md) | Required, Read-only | - |
| `gameIndices` | [`TypeGameIndex[]`](../../doc/models/type-game-index.md) | Required, Read-only | - |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `moveDamageClass` | [`MoveDamageClassSummary`](../../doc/models/move-damage-class-summary.md) | Required | - |
| `names` | [`AbilityName[]`](../../doc/models/ability-name.md) | Required, Read-only | - |
| `pokemon` | [`Pokemon5[]`](../../doc/models/pokemon-5.md) | Required, Read-only | - |
| `moves` | [`MoveSummary[]`](../../doc/models/move-summary.md) | Required, Read-only | - |
| `sprites` | [`Record<string, Sprites3>`](../../doc/models/sprites-3.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { TypeDetail } from 'pok-apilib';

const typeDetail: TypeDetail = {
  id: 124,
  name: 'name0',
  damageRelations: {
    noDamageTo: [
      {
        name: 'flying',
        url: 'https://pokeapi.co/api/v2/type/3/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    halfDamageTo: [
      {
        name: 'bug',
        url: 'https://pokeapi.co/api/v2/type/7/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    doubleDamageTo: [
      {
        name: 'poison',
        url: 'https://pokeapi.co/api/v2/type/4/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    noDamageFrom: [
      {
        name: 'electric',
        url: 'https://pokeapi.co/api/v2/type/13/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    halfDamageFrom: [
      {
        name: 'poison',
        url: 'https://pokeapi.co/api/v2/type/4/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    doubleDamageFrom: [
      {
        name: 'water',
        url: 'https://pokeapi.co/api/v2/type/11/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      }
    ],
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  pastDamageRelations: [
    {
      generation: {
        name: 'generation-vi',
        url: 'https://pokeapi.co/api/v2/generation/6/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      damageRelations: {
        noDamageTo: [
          {
            name: 'flying',
            url: 'https://pokeapi.co/api/v2/type/3/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        halfDamageTo: [
          {
            name: 'bug',
            url: 'https://pokeapi.co/api/v2/type/7/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        doubleDamageTo: [
          {
            name: 'poison',
            url: 'https://pokeapi.co/api/v2/type/4/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        noDamageFrom: [
          {
            name: 'electric',
            url: 'https://pokeapi.co/api/v2/type/13/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        halfDamageFrom: [
          {
            name: 'poison',
            url: 'https://pokeapi.co/api/v2/type/4/',
            additionalProperties: {
              'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
            },
          }
        ],
        doubleDamageFrom: [
          {
            name: 'water',
            url: 'https://pokeapi.co/api/v2/type/11/',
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
    }
  ],
  gameIndices: [
    {
      gameIndex: 32,
      generation: {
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
  generation: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  moveDamageClass: {
    name: 'name6',
    url: 'url0',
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
  pokemon: [
    {
      slot: 1,
      pokemon: {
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
  moves: [
    {
      name: 'name4',
      url: 'url8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  sprites: {
    'sprites': {
      nameIcon: 'name-icon0',
      additionalProperties: {
        'generation-iii': { 'colosseum': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/colosseum/1.png' }, 'emerald': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/emerald/1.png' }, 'firered-leafgreen': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/firered-leafgreen/1.png' }, 'ruby-sapphire': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/ruby-sapphire/1.png' }, 'xd': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/xd/1.png' } }
      },
    }
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

