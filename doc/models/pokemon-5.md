
# Pokemon 5

*This model accepts additional fields of type unknown.*

## Structure

`Pokemon5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `slot` | `number \| undefined` | Optional | - |
| `pokemon` | [`Pokemon6 \| undefined`](../../doc/models/pokemon-6.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Pokemon5 } from 'pok-apilib';

const pokemon5: Pokemon5 = {
  slot: 1,
  pokemon: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

