
# Version Detail 3

*This model accepts additional fields of type unknown.*

## Structure

`VersionDetail3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `rarity` | `number` | Required | - |
| `version` | [`Version`](../../doc/models/version.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionDetail3 } from 'pok-apilib';

const versionDetail3: VersionDetail3 = {
  rarity: 5,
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

