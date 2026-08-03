
# Version Group Detail 2

*This model accepts additional fields of type unknown.*

## Structure

`VersionGroupDetail2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `levelLearnedAt` | `number` | Required | - |
| `moveLearnMethod` | [`MoveLearnMethod`](../../doc/models/move-learn-method.md) | Required | - |
| `versionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionGroupDetail2 } from 'pok-apilib';

const versionGroupDetail2: VersionGroupDetail2 = {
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
};
```

