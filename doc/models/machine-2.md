
# Machine 2

*This model accepts additional fields of type unknown.*

## Structure

`Machine2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Machine2 } from 'pok-apilib';

const machine2: Machine2 = {
  url: 'https://pokeapi.co/api/v2/machine/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

