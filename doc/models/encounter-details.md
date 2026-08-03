
# Encounter Details

*This model accepts additional fields of type unknown.*

## Structure

`EncounterDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `minLevel` | `number` | Required | - |
| `maxLevel` | `number` | Required | - |
| `conditionValues` | [`ConditionValues \| undefined`](../../doc/models/condition-values.md) | Optional | - |
| `chance` | `number` | Required | - |
| `method` | [`Method`](../../doc/models/method.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterDetails } from 'pok-apilib';

const encounterDetails: EncounterDetails = {
  minLevel: 20,
  maxLevel: 30,
  chance: 60,
  method: {
    name: 'surf',
    url: 'https://pokeapi.co/api/v2/encounter-method/5/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  conditionValues: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

