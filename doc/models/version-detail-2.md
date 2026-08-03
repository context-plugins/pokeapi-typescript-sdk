
# Version Detail 2

*This model accepts additional fields of type unknown.*

## Structure

`VersionDetail2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | [`Version`](../../doc/models/version.md) | Required | - |
| `maxChance` | `number` | Required | - |
| `encounterDetails` | [`EncounterDetails`](../../doc/models/encounter-details.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionDetail2 } from 'pok-apilib';

const versionDetail2: VersionDetail2 = {
  version: {
    name: 'ruby',
    url: 'https://pokeapi.co/api/v2/version/7/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  maxChance: 60,
  encounterDetails: {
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
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

