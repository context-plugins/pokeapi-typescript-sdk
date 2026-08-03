
# Pokemon 6

*This model accepts additional fields of type unknown.*

## Structure

`Pokemon6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | The name of the pokemon |
| `url` | `string \| undefined` | Optional | The URL to get more information about the pokemon |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Pokemon6 } from 'pok-apilib';

const pokemon6: Pokemon6 = {
  name: 'sandshrew',
  url: 'https://pokeapi.co/api/v2/pokemon/27/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

