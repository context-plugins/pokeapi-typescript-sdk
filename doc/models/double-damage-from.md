
# Double Damage From

*This model accepts additional fields of type unknown.*

## Structure

`DoubleDamageFrom`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { DoubleDamageFrom } from 'pok-apilib';

const doubleDamageFrom: DoubleDamageFrom = {
  name: 'water',
  url: 'https://pokeapi.co/api/v2/type/11/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

