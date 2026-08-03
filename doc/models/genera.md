
# Genera

*This model accepts additional fields of type unknown.*

## Structure

`Genera`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `genus` | `string` | Required | - |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Genera } from 'pok-apilib';

const genera: Genera = {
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
};
```

