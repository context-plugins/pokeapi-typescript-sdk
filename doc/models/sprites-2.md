
# Sprites 2

*This model accepts additional fields of type string | null.*

## Structure

`Sprites2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mDefault` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, string \| null>` | Optional | - |

## Example

```ts
import { Sprites2 } from 'pok-apilib';

const sprites2: Sprites2 = {
  mDefault: 'default8',
  additionalProperties: {
    'back_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/412.png',
    'back_female': 'Sprites2_additionalProperties4',
    'back_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/412.png',
    'back_shiny_female': 'Sprites2_additionalProperties6',
    'front_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/412.png',
    'front_female': 'Sprites2_additionalProperties8',
    'front_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/412.png',
    'front_shiny_female': 'Sprites2_additionalProperties0'
  },
};
```

