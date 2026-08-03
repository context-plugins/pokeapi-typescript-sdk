
# Machine Detail

*This model accepts additional fields of type unknown.*

## Structure

`MachineDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `item` | [`ItemSummary`](../../doc/models/item-summary.md) | Required | - |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `move` | [`MoveSummary`](../../doc/models/move-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MachineDetail } from 'pok-apilib';

const machineDetail: MachineDetail = {
  id: 188,
  item: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionGroup: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  move: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

