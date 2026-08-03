
# No Damage To

*This model accepts additional fields of type unknown.*

## Structure

`NoDamageTo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { NoDamageTo } from 'pok-apilib';

const noDamageTo: NoDamageTo = {
  name: 'flying',
  url: 'https://pokeapi.co/api/v2/type/3/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

