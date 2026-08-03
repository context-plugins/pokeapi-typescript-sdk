
# Held by Pokemon

*This model accepts additional fields of type unknown.*

## Structure

`HeldByPokemon`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pokemon` | [`Pokemon1`](../../doc/models/pokemon-1.md) | Required | - |
| `versionDetails` | [`VersionDetail3[]`](../../doc/models/version-detail-3.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { HeldByPokemon } from 'pok-apilib';

const heldByPokemon: HeldByPokemon = {
  pokemon: {
    name: 'gloom',
    url: 'https://pokeapi.co/api/v2/pokemon/44/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  versionDetails: [
    {
      rarity: 5,
      version: {
        name: 'ruby',
        url: 'https://pokeapi.co/api/v2/version/7/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

