
# Half Damage To

*This model accepts additional fields of type unknown.*

## Structure

`HalfDamageTo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { HalfDamageTo } from 'pok-apilib';

const halfDamageTo: HalfDamageTo = {
  name: 'bug',
  url: 'https://pokeapi.co/api/v2/type/7/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

