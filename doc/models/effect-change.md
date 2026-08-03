
# Effect Change

*This model accepts additional fields of type unknown.*

## Structure

`EffectChange`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `effectEntries` | [`EffectEntry2[]`](../../doc/models/effect-entry-2.md) | Required | - |
| `versionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EffectChange } from 'pok-apilib';

const effectChange: EffectChange = {
  effectEntries: [
    {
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
    }
  ],
  versionGroup: {
    name: '1',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

