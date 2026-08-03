
# Attribute

*This model accepts additional fields of type unknown.*

## Structure

`Attribute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Attribute } from 'pok-apilib';

const attribute: Attribute = {
  name: 'countable',
  url: 'https://pokeapi.co/api/v2/item-attribute/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

