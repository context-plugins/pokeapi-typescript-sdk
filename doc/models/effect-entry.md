
# Effect Entry

*This model accepts additional fields of type unknown.*

## Structure

`EffectEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effect` | `string` | Required | - |
| `shortEffect` | `string` | Required | - |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EffectEntry } from 'pok-apilib';

const effectEntry: EffectEntry = {
  effect: 'Inflicts regular damage.',
  shortEffect: 'Inflicts regular damage with no additional effect.',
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

