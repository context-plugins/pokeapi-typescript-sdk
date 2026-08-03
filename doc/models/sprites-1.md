
# Sprites 1

*This model accepts additional fields of type string | null.*

## Structure

`Sprites1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `frontDefault` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, string \| null>` | Optional | - |

## Example

```ts
import { Sprites1 } from 'pok-apilib';

const sprites1: Sprites1 = {
  frontDefault: 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png',
  additionalProperties: {
    'back_default': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/1.png',
    'back_female': 'Sprites1_additionalProperties9',
    'back_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/back/shiny/1.png',
    'back_shiny_female': 'Sprites1_additionalProperties1',
    'front_female': 'Sprites1_additionalProperties2',
    'front_shiny': 'https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/shiny/1.png',
    'front_shiny_female': 'Sprites1_additionalProperties4'
  },
};
```

