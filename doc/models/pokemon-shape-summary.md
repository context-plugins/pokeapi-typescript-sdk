
# Pokemon Shape Summary

*This model accepts additional fields of type unknown.*

## Structure

`PokemonShapeSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonShapeSummary } from 'pok-apilib';

const pokemonShapeSummary: PokemonShapeSummary = {
  name: 'name8',
  url: 'url2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

