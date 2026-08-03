
# Effect Entry 2

*This model accepts additional fields of type unknown.*

## Structure

`EffectEntry2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effect` | `string` | Required | - |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EffectEntry2 } from 'pok-apilib';

const effectEntry2: EffectEntry2 = {
  effect: 'Hits Pokémon under the effects of dig and fly.',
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

