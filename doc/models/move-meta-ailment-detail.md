
# Move Meta Ailment Detail

*This model accepts additional fields of type unknown.*

## Structure

`MoveMetaAilmentDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `moves` | [`Move[]`](../../doc/models/move.md) | Required, Read-only | - |
| `names` | [`MoveMetaAilmentName[]`](../../doc/models/move-meta-ailment-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveMetaAilmentDetail } from 'pok-apilib';

const moveMetaAilmentDetail: MoveMetaAilmentDetail = {
  id: 76,
  name: 'name6',
  moves: [
    {
      name: 'thunder-punch',
      url: 'https://pokeapi.co/api/v2/move/9/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  names: [
    {
      name: 'name0',
      language: {
        name: 'name2',
        url: 'url6',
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

