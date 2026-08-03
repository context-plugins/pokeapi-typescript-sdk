
# Past Type

*This model accepts additional fields of type unknown.*

## Structure

`PastType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `generation` | [`Generation`](../../doc/models/generation.md) | Required | - |
| `types` | [`Type[]`](../../doc/models/type.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PastType } from 'pok-apilib';

const pastType: PastType = {
  generation: {
    name: 'generation-vi',
    url: 'https://pokeapi.co/api/v2/generation/6/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  types: [
    {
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
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

