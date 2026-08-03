
# Awesome Name

*This model accepts additional fields of type unknown.*

## Structure

`AwesomeName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `awesomeName` | `string` | Required | - |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AwesomeName } from 'pok-apilib';

const awesomeName: AwesomeName = {
  awesomeName: 'Pomaceous',
  language: {
    name: 'en',
    url: 'https://pokeapi.co/api/v2/language/9/',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

