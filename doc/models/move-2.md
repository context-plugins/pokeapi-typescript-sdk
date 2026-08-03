
# Move 2

*This model accepts additional fields of type unknown.*

## Structure

`Move2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `move` | [`Move`](../../doc/models/move.md) | Required | - |
| `versionGroupDetails` | [`VersionGroupDetail2[]`](../../doc/models/version-group-detail-2.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Move2 } from 'pok-apilib';

const move2: Move2 = {
  move: {
    name: 'thunder-punch',
    url: 'https://pokeapi.co/api/v2/move/9/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionGroupDetails: [
    {
      levelLearnedAt: 1,
      moveLearnMethod: {
        name: 'level-up',
        url: 'https://pokeapi.co/api/v2/move-learn-method/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      versionGroup: {
        name: '1',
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

