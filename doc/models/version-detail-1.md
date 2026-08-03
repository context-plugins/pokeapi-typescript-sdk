
# Version Detail 1

*This model accepts additional fields of type unknown.*

## Structure

`VersionDetail1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rate` | `number` | Required | - |
| `version` | [`Version`](../../doc/models/version.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionDetail1 } from 'pok-apilib';

const versionDetail1: VersionDetail1 = {
  rate: 5,
  version: {
    name: 'ruby',
    url: 'https://pokeapi.co/api/v2/version/7/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

