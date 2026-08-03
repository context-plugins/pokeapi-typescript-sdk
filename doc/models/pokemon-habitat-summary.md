
# Pokemon Habitat Summary

*This model accepts additional fields of type unknown.*

## Structure

`PokemonHabitatSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonHabitatSummary } from 'pok-apilib';

const pokemonHabitatSummary: PokemonHabitatSummary = {
  name: 'name2',
  url: 'url6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

