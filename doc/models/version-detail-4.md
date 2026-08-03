
# Version Detail 4

*This model accepts additional fields of type unknown.*

## Structure

`VersionDetail4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encounterDetails` | [`EncounterDetails1[]`](../../doc/models/encounter-details-1.md) | Required | - |
| `maxChance` | `number` | Required | - |
| `version` | [`Version`](../../doc/models/version.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionDetail4 } from 'pok-apilib';

const versionDetail4: VersionDetail4 = {
  encounterDetails: [
    {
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
    }
  ],
  maxChance: 100,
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
};
```

