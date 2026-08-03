
# Pokemon Game Index

*This model accepts additional fields of type unknown.*

## Structure

`PokemonGameIndex`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `gameIndex` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `version` | [`VersionSummary`](../../doc/models/version-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonGameIndex } from 'pok-apilib';

const pokemonGameIndex: PokemonGameIndex = {
  gameIndex: 82,
  version: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

