
# Damage Relations

*This model accepts additional fields of type unknown.*

## Structure

`DamageRelations`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `noDamageTo` | [`NoDamageTo[]`](../../doc/models/no-damage-to.md) | Required | - |
| `halfDamageTo` | [`HalfDamageTo[]`](../../doc/models/half-damage-to.md) | Required | - |
| `doubleDamageTo` | [`DoubleDamageTo[]`](../../doc/models/double-damage-to.md) | Required | - |
| `noDamageFrom` | [`NoDamageFrom[]`](../../doc/models/no-damage-from.md) | Required | - |
| `halfDamageFrom` | [`HalfDamageFrom[]`](../../doc/models/half-damage-from.md) | Required | - |
| `doubleDamageFrom` | [`DoubleDamageFrom[]`](../../doc/models/double-damage-from.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { DamageRelations } from 'pok-apilib';

const damageRelations: DamageRelations = {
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
};
```

