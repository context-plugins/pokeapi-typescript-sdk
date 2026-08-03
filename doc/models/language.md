
# Language

*This model accepts additional fields of type unknown.*

## Structure

`Language`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Language } from 'pok-apilib';

const language: Language = {
  name: 'en',
  url: 'https://pokeapi.co/api/v2/language/9/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

