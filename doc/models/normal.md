
# Normal

*This model accepts additional fields of type unknown.*

## Structure

`Normal`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `useBefore` | [`UseBefore[] \| null`](../../doc/models/use-before.md) | Required | - |
| `useAfter` | [`UseAfter[] \| null`](../../doc/models/use-after.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Normal } from 'pok-apilib';

const normal: Normal = {
  useBefore: [
    {
      name: 'fire-punch',
      url: 'https://pokeapi.co/api/v2/move/7/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  useAfter: [
    {
      name: 'ice-punch',
      url: 'https://pokeapi.co/api/v2/move/8/',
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

