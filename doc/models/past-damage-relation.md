
# Past Damage Relation

*This model accepts additional fields of type unknown.*

## Structure

`PastDamageRelation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `generation` | [`Generation`](../../doc/models/generation.md) | Required | - |
| `damageRelations` | [`DamageRelations`](../../doc/models/damage-relations.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PastDamageRelation } from 'pok-apilib';

const pastDamageRelation: PastDamageRelation = {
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
};
```

