
# Area

*This model accepts additional fields of type unknown.*

## Structure

`Area`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Area } from 'pok-apilib';

const area: Area = {
  name: 'field',
  url: 'https://pokeapi.co/api/v2/pal-park-area/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

