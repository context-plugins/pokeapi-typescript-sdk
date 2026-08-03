
# Berry

*This model accepts additional fields of type unknown.*

## Structure

`Berry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `potency` | `number` | Required | - |
| `berry` | [`Berry1`](../../doc/models/berry-1.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Berry } from 'pok-apilib';

const berry: Berry = {
  potency: 10,
  berry: {
    name: 'rowap',
    url: 'https://pokeapi.co/api/v2/berry/64/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

