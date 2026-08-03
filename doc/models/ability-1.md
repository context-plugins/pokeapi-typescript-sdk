
# Ability 1

*This model accepts additional fields of type unknown.*

## Structure

`Ability1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Ability1 } from 'pok-apilib';

const ability1: Ability1 = {
  name: 'sand-veil',
  url: 'https://pokeapi.co/api/v2/ability/8/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

