
# Affecting Natures 1

*This model accepts additional fields of type unknown.*

## Structure

`AffectingNatures1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `increase` | [`Increase2[]`](../../doc/models/increase-2.md) | Required | - |
| `decrease` | [`Decrease2[]`](../../doc/models/decrease-2.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AffectingNatures1 } from 'pok-apilib';

const affectingNatures1: AffectingNatures1 = {
  increase: [
    {
      name: 'lonely',
      url: 'https://pokeapi.co/api/v2/nature/6/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  decrease: [
    {
      name: 'bold',
      url: 'https://pokeapi.co/api/v2/nature/2/',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

