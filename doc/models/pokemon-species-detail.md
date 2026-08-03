
# Pokemon Species Detail

*This model accepts additional fields of type unknown.*

## Structure

`PokemonSpeciesDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `order` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `genderRate` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `captureRate` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `baseHappiness` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `isBaby` | `boolean \| undefined` | Optional | - |
| `isLegendary` | `boolean \| undefined` | Optional | - |
| `isMythical` | `boolean \| undefined` | Optional | - |
| `hatchCounter` | `number \| null \| undefined` | Optional | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `hasGenderDifferences` | `boolean \| undefined` | Optional | - |
| `formsSwitchable` | `boolean \| undefined` | Optional | - |
| `growthRate` | [`GrowthRateSummary`](../../doc/models/growth-rate-summary.md) | Required | - |
| `pokedexNumbers` | [`PokemonDexEntry[]`](../../doc/models/pokemon-dex-entry.md) | Required, Read-only | - |
| `eggGroups` | [`EggGroup[]`](../../doc/models/egg-group.md) | Required, Read-only | - |
| `color` | [`PokemonColorSummary`](../../doc/models/pokemon-color-summary.md) | Required | - |
| `shape` | [`PokemonShapeSummary`](../../doc/models/pokemon-shape-summary.md) | Required | - |
| `evolvesFromSpecies` | [`PokemonSpeciesSummary`](../../doc/models/pokemon-species-summary.md) | Required | - |
| `evolutionChain` | [`EvolutionChainSummary`](../../doc/models/evolution-chain-summary.md) | Required | - |
| `habitat` | [`PokemonHabitatSummary`](../../doc/models/pokemon-habitat-summary.md) | Required | - |
| `generation` | [`GenerationSummary`](../../doc/models/generation-summary.md) | Required | - |
| `names` | [`Name[]`](../../doc/models/name.md) | Required, Read-only | - |
| `palParkEncounters` | [`PalParkEncounter[]`](../../doc/models/pal-park-encounter.md) | Required, Read-only | - |
| `formDescriptions` | [`PokemonSpeciesDescription[]`](../../doc/models/pokemon-species-description.md) | Required, Read-only | - |
| `flavorTextEntries` | [`PokemonSpeciesFlavorText[]`](../../doc/models/pokemon-species-flavor-text.md) | Required, Read-only | - |
| `genera` | [`Genera[]`](../../doc/models/genera.md) | Required, Read-only | - |
| `varieties` | [`Variety[]`](../../doc/models/variety.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PokemonSpeciesDetail } from 'pok-apilib';

const pokemonSpeciesDetail: PokemonSpeciesDetail = {
  id: 94,
  name: 'name2',
  growthRate: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  pokedexNumbers: [
    {
      entryNumber: 122,
      pokedex: {
        name: 'name0',
        url: 'url4',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  eggGroups: [
    {
      name: 'monster',
      url: 'https://pokeapi.co/api/v2/egg-group/1/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  color: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  shape: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  evolvesFromSpecies: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  evolutionChain: {
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  habitat: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  generation: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  names: [
    {
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      name: 'Plant Cloak',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  palParkEncounters: [
    {
      area: {
        name: 'field',
        url: 'https://pokeapi.co/api/v2/pal-park-area/2/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      baseScore: 50,
      rate: 30,
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  formDescriptions: [
    {
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      description: 'description4',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  flavorTextEntries: [
    {
      flavorText: 'flavor_text8',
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
    }
  ],
  genera: [
    {
      genus: 'Seed Pokémon',
      language: {
        name: 'en',
        url: 'https://pokeapi.co/api/v2/language/9/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  varieties: [
    {
      isDefault: false,
      pokemon: {
        name: 'gloom',
        url: 'https://pokeapi.co/api/v2/pokemon/44/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  order: 50,
  genderRate: 76,
  captureRate: 28,
  baseHappiness: 130,
  isBaby: false,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

