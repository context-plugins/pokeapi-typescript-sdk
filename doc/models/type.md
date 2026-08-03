
# Type

*This model accepts additional fields of type unknown.*

## Structure

`Type`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `slot` | `number` | Required | - |
| `type` | [`Type1`](../../doc/models/type-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Type } from 'pok-apilib';

const type: Type = {
  slot: 1,
  type: {
    name: 'ghost',
    url: 'https://pokeapi.co/api/v2/type/8/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

