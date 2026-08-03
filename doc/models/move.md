
# Move

*This model accepts additional fields of type unknown.*

## Structure

`Move`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Move } from 'pok-apilib';

const move: Move = {
  name: 'thunder-punch',
  url: 'https://pokeapi.co/api/v2/move/9/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

