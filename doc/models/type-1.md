
# Type 1

*This model accepts additional fields of type unknown.*

## Structure

`Type1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Type1 } from 'pok-apilib';

const type1: Type1 = {
  name: 'ghost',
  url: 'https://pokeapi.co/api/v2/type/8/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

