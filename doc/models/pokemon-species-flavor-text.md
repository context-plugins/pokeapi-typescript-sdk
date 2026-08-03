
# Pokemon Species Flavor Text

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpeciesFlavorText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flavorText` | `string` | Required | - |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `version` | [`VersionSummary`](../../doc/models/version-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpeciesFlavorText } from 'pok-apilib';

const pokemonSpeciesFlavorText: PokemonSpeciesFlavorText = {
  flavorText: 'flavor_text0',
  language: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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

