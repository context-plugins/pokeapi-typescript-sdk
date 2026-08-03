
# Stat

*This model accepts additional fields of type unknown.*

## Structure

`Stat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Stat } from 'pok-apilib';

const stat: Stat = {
  name: 'attack',
  url: 'https://pokeapi.co/api/v2/stat/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

