
# Pal Park Encounter

*This model accepts additional fields of type unknown.*

## Structure

`PalParkEncounter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `area` | [`Area`](../../doc/models/area.md) | Required | - |
| `baseScore` | `number` | Required | - |
| `rate` | `number` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PalParkEncounter } from 'pok-apilib';

const palParkEncounter: PalParkEncounter = {
  area: {
    name: 'field',
    url: 'https://pokeapi.co/api/v2/pal-park-area/2/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  baseScore: 50,
  rate: 30,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

