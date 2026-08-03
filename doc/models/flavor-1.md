
# Flavor 1

*This model accepts additional fields of type unknown.*

## Structure

`Flavor1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | The name of the flavor |
| `url` | `string \| undefined` | Optional | The URL to get more information about the flavor |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Flavor1 } from 'pok-apilib';

const flavor1: Flavor1 = {
  name: 'spicy',
  url: 'https://pokeapi.co/api/v2/berry-flavor/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

