
# Encounter Method Rate

*This model accepts additional fields of type unknown.*

## Structure

`EncounterMethodRate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encounterMethod` | [`EncounterMethod`](../../doc/models/encounter-method.md) | Required | - |
| `versionDetails` | [`VersionDetail1[]`](../../doc/models/version-detail-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterMethodRate } from 'pok-apilib';

const encounterMethodRate: EncounterMethodRate = {
  encounterMethod: {
    name: 'old-rod',
    url: 'https://pokeapi.co/api/v2/encounter-method/2/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionDetails: [
    {
      rate: 5,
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
};
```

