
# Form Name

*This model accepts additional fields of type unknown.*

## Structure

`FormName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `name` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { FormName } from 'pok-apilib';

const formName: FormName = {
  language: {
    name: 'en',
    url: 'https://pokeapi.co/api/v2/language/9/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  name: 'Plant Cloak',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

