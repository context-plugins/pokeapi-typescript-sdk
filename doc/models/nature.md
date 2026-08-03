
# Nature

*This model accepts additional fields of type unknown.*

## Structure

`Nature`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Nature } from 'pok-apilib';

const nature: Nature = {
  name: 'hardy',
  url: 'https://pokeapi.co/api/v2/nature/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

