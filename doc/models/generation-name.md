
# Generation Name

*This model accepts additional fields of type unknown.*

## Structure

`GenerationName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { GenerationName } from 'pok-apilib';

const generationName: GenerationName = {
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
};
```

