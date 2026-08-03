
# Double Damage To

*This model accepts additional fields of type unknown.*

## Structure

`DoubleDamageTo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { DoubleDamageTo } from 'pok-apilib';

const doubleDamageTo: DoubleDamageTo = {
  name: 'poison',
  url: 'https://pokeapi.co/api/v2/type/4/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

