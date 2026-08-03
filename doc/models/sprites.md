
# Sprites

*This model accepts additional fields of type unknown.*

## Structure

`Sprites`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mDefault` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Sprites } from 'pok-apilib';

const sprites: Sprites = {
  mDefault: 'https://pokeapi.co/media/sprites/items/master-ball.png',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

