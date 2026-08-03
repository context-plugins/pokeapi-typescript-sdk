
# Decrease 2

*This model accepts additional fields of type unknown.*

## Structure

`Decrease2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Decrease2 } from 'pok-apilib';

const decrease2: Decrease2 = {
  name: 'bold',
  url: 'https://pokeapi.co/api/v2/nature/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

