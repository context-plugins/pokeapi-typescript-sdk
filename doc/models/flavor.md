
# Flavor

*This model accepts additional fields of type unknown.*

## Structure

`Flavor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `potency` | `number` | Required | - |
| `flavor` | [`Flavor1`](../../doc/models/flavor-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Flavor } from 'pok-apilib';

const flavor: Flavor = {
  potency: 10,
  flavor: {
    name: 'spicy',
    url: 'https://pokeapi.co/api/v2/berry-flavor/1/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

