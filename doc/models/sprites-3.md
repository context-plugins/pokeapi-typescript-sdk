
# Sprites 3

*This model accepts additional fields of type unknown.*

## Structure

`Sprites3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nameIcon` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Sprites3 } from 'pok-apilib';

const sprites3: Sprites3 = {
  nameIcon: 'name-icon6',
  additionalProperties: {
    'colosseum': { 'name_icon': 'https: //raw.githubusercontent.com/PokeAPI/sprites/master/sprites/types/generation-iii/colosseum/1.png' }
  },
};
```

