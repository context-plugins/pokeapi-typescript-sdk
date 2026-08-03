
# Use Before

*This model accepts additional fields of type unknown.*

## Structure

`UseBefore`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { UseBefore } from 'pok-apilib';

const useBefore: UseBefore = {
  name: 'fire-punch',
  url: 'https://pokeapi.co/api/v2/move/7/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

