
# Berry 1

*This model accepts additional fields of type unknown.*

## Structure

`Berry1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | The name of the berry |
| `url` | `string \| undefined` | Optional | The URL to get more information about the berry |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Berry1 } from 'pok-apilib';

const berry1: Berry1 = {
  name: 'rowap',
  url: 'https://pokeapi.co/api/v2/berry/64/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

