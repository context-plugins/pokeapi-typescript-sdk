
# Pokemon Form Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonFormDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `order` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `formOrder` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `isDefault` | `boolean \| undefined` | Optional | - |
| `isBattleOnly` | `boolean \| undefined` | Optional | - |
| `isMega` | `boolean \| undefined` | Optional | - |
| `formName` | `string` | Required | **Constraints**: *Maximum Length*: `30` |
| `pokemon` | [`PokemonSummary`](../../doc/models/pokemon-summary.md) | Required | - |
| `sprites` | [`Sprites2`](../../doc/models/sprites-2.md) | Required, Read-only | - |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `formNames` | [`FormName[]`](../../doc/models/form-name.md) | Required, Read-only | - |
| `names` | [`Name[]`](../../doc/models/name.md) | Required, Read-only | - |
| `types` | [`Type[]`](../../doc/models/type.md) | Required, Read-only | - |
| `triggerConditions` | [`TriggerCondition[]`](../../doc/models/trigger-condition.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonFormDetail } from 'pok-apilib';

const pokemonFormDetail: PokemonFormDetail = {
  id: 8,
  name: 'name4',
  formName: 'form_name4',
  pokemon: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  sprites: {
    mDefault: 'default6',
    additionalProperties: {
      'back_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/412.png',
      'back_female': 'Sprites2_additionalProperties4',
      'back_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/412.png',
      'back_shiny_female': 'Sprites2_additionalProperties6',
      'front_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/412.png',
      'front_female': 'Sprites2_additionalProperties8',
      'front_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/412.png',
      'front_shiny_female': 'Sprites2_additionalProperties0'
    },
  },
  versionGroup: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  formNames: [
    {
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      name: 'Plant Cloak',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  names: [
    {
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      name: 'Plant Cloak',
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
  triggerConditions: [
    {
      trigger: 'held-item',
      name: 'venusaurite',
      url: 'https://pokeapi.co/api/v2/item/698/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  order: 136,
  formOrder: 6,
  isDefault: false,
  isBattleOnly: false,
  isMega: false,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

