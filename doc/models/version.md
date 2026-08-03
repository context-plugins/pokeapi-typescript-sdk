
# Version

*This model accepts additional fields of type unknown.*

## Structure

`Version`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Version } from 'pok-apilib';

const version: Version = {
  name: 'ruby',
  url: 'https://pokeapi.co/api/v2/version/7/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

