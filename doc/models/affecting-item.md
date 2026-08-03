
# Affecting Item

*This model accepts additional fields of type unknown.*

## Structure

`AffectingItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AffectingItem } from 'pok-apilib';

const affectingItem: AffectingItem = {
  name: 'protein',
  url: 'https://pokeapi.co/api/v2/item/46/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

