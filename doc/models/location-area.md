
# Location Area

*This model accepts additional fields of type unknown.*

## Structure

`LocationArea`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LocationArea } from 'pok-apilib';

const locationArea: LocationArea = {
  name: 'cerulean-city-area',
  url: 'https://pokeapi.co/api/v2/location-area/281/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

