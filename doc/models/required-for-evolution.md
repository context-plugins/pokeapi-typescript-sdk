
# Required for Evolution

*This model accepts additional fields of type unknown.*

## Structure

`RequiredForEvolution`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { RequiredForEvolution } from 'pok-apilib';

const requiredForEvolution: RequiredForEvolution = {
  name: 'wormadam',
  url: 'https://pokeapi.co/api/v2/pokemon-species/413/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

