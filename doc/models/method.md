
# Method

*This model accepts additional fields of type unknown.*

## Structure

`Method`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Method } from 'pok-apilib';

const method: Method = {
  name: 'surf',
  url: 'https://pokeapi.co/api/v2/encounter-method/5/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

