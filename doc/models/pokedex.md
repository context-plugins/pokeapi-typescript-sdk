
# Pokedex

*This model accepts additional fields of type unknown.*

## Structure

`Pokedex`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Pokedex } from 'pok-apilib';

const pokedex: Pokedex = {
  name: 'kanto',
  url: 'https://pokeapi.co/api/v2/pokedex/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

