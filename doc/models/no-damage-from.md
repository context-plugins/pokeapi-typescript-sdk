
# No Damage From

*This model accepts additional fields of type unknown.*

## Structure

`NoDamageFrom`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { NoDamageFrom } from 'pok-apilib';

const noDamageFrom: NoDamageFrom = {
  name: 'electric',
  url: 'https://pokeapi.co/api/v2/type/13/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

