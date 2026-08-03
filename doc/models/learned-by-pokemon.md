
# Learned by Pokemon

*This model accepts additional fields of type unknown.*

## Structure

`LearnedByPokemon`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LearnedByPokemon } from 'pok-apilib';

const learnedByPokemon: LearnedByPokemon = {
  name: 'clefairy',
  url: 'https://pokeapi.co/api/v2/pokemon/35/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

