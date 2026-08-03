
# Past Ability

*This model accepts additional fields of type unknown.*

## Structure

`PastAbility`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `abilities` | [`Ability[]`](../../doc/models/ability.md) | Required | - |
| `generation` | [`Generation`](../../doc/models/generation.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { PastAbility } from 'pok-apilib';

const pastAbility: PastAbility = {
  abilities: [
    {
      ability: {
        name: 'sand-veil',
        url: 'https://pokeapi.co/api/v2/ability/8/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      isHidden: false,
      slot: 1,
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  generation: {
    name: 'generation-vi',
    url: 'https://pokeapi.co/api/v2/generation/6/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

