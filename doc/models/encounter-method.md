
# Encounter Method

*This model accepts additional fields of type unknown.*

## Structure

`EncounterMethod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EncounterMethod } from 'pok-apilib';

const encounterMethod: EncounterMethod = {
  name: 'old-rod',
  url: 'https://pokeapi.co/api/v2/encounter-method/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

