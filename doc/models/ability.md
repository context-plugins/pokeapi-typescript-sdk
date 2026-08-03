
# Ability

*This model accepts additional fields of type unknown.*

## Structure

`Ability`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ability` | [`Ability1`](../../doc/models/ability-1.md) | Required | - |
| `isHidden` | `boolean` | Required | - |
| `slot` | `number` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Ability } from 'pok-apilib';

const ability: Ability = {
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
};
```

