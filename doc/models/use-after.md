
# Use After

*This model accepts additional fields of type unknown.*

## Structure

`UseAfter`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { UseAfter } from 'pok-apilib';

const useAfter: UseAfter = {
  name: 'ice-punch',
  url: 'https://pokeapi.co/api/v2/move/8/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

