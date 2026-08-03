
# Paginated Pokemon Species Summary List

*This model accepts additional fields of type unknown.*

## Structure

`PaginatedPokemonSpeciesSummaryList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `number` | Required | - |
| `next` | `string \| null \| undefined` | Optional | - |
| `previous` | `string \| null \| undefined` | Optional | - |
| `results` | [`PokemonSpeciesSummary[]`](../../doc/models/pokemon-species-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PaginatedPokemonSpeciesSummaryList } from 'pok-apilib';

const paginatedPokemonSpeciesSummaryList: PaginatedPokemonSpeciesSummaryList = {
  count: 123,
  results: [
    {
      name: 'name6',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  next: 'http://api.example.org/accounts/?offset=400&limit=100',
  previous: 'http://api.example.org/accounts/?offset=200&limit=100',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

