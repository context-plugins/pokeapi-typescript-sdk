
# Language Detail

*This model accepts additional fields of type unknown.*

## Structure

`LanguageDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `official` | `boolean \| undefined` | Optional | - |
| `iso639` | `string` | Required | **Constraints**: *Maximum Length*: `10` |
| `iso3166` | `string` | Required | **Constraints**: *Maximum Length*: `2` |
| `names` | [`LanguageName[]`](../../doc/models/language-name.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { LanguageDetail } from 'pok-apilib';

const languageDetail: LanguageDetail = {
  id: 20,
  name: 'name4',
  iso639: 'iso6396',
  iso3166: 'iso31664',
  names: [
    {
      name: 'name0',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  official: false,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

