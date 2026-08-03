
# Machine 1

*This model accepts additional fields of type unknown.*

## Structure

`Machine1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `machine` | [`Machine2`](../../doc/models/machine-2.md) | Required | - |
| `versionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Machine1 } from 'pok-apilib';

const machine1: Machine1 = {
  machine: {
    url: 'https://pokeapi.co/api/v2/machine/1/',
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

