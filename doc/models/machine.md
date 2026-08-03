
# Machine

*This model accepts additional fields of type unknown.*

## Structure

`Machine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `machine` | `string` | Required | - |
| `versionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Machine } from 'pok-apilib';

const machine: Machine = {
  machine: 'https://pokeapi.co/api/v2/machine/1/',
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

