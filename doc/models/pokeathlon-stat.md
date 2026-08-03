
# Pokeathlon Stat

*This model accepts additional fields of type unknown.*

## Structure

`PokeathlonStat`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokeathlonStat } from 'pok-apilib';

const pokeathlonStat: PokeathlonStat = {
  name: 'power',
  url: 'https://pokeapi.co/api/v2/pokeathlon-stat/2/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

