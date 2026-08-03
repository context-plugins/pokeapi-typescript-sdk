
# Species

*This model accepts additional fields of type unknown.*

## Structure

`Species`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Species } from 'pok-apilib';

const species: Species = {
  name: 'happiny',
  url: 'https://pokeapi.co/api/v2/pokemon-species/440/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

