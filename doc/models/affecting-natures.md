
# Affecting Natures

*This model accepts additional fields of type unknown.*

## Structure

`AffectingNatures`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `decrease` | [`Decrease[]`](../../doc/models/decrease.md) | Required | - |
| `increase` | [`Increase[]`](../../doc/models/increase.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AffectingNatures } from 'pok-apilib';

const affectingNatures: AffectingNatures = {
  decrease: [
    {
      maxChange: -1,
      nature: {
        name: 'hardy',
        url: 'https://pokeapi.co/api/v2/nature/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  increase: [
    {
      maxChange: 2,
      nature: {
        name: 'hardy',
        url: 'https://pokeapi.co/api/v2/nature/1/',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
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

