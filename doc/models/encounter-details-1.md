
# Encounter Details 1

*This model accepts additional fields of type unknown.*

## Structure

`EncounterDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chance` | `number` | Required | - |
| `conditionValues` | [`ConditionValues[]`](../../doc/models/condition-values.md) | Required | - |
| `maxLevel` | `number` | Required | - |
| `method` | [`Method`](../../doc/models/method.md) | Required | - |
| `minLevel` | `number` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterDetails1 } from 'pok-apilib';

const encounterDetails1: EncounterDetails1 = {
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
};
```

