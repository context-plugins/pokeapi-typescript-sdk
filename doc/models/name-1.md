
# Name 1

*This model accepts additional fields of type unknown.*

## Structure

`Name1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required | - |
| `name` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Name1 } from 'pok-apilib';

const name1: Name1 = {
  url: 'https://pokeapi.co/api/v2/language/9/',
  name: 'Ball',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

