
# Generation

*This model accepts additional fields of type unknown.*

## Structure

`Generation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Generation } from 'pok-apilib';

const generation: Generation = {
  name: 'generation-vi',
  url: 'https://pokeapi.co/api/v2/generation/6/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

