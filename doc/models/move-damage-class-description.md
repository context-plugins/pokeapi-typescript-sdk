
# Move Damage Class Description

*This model accepts additional fields of type unknown.*

## Structure

`MoveDamageClassDescription`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `string \| undefined` | Optional | **Constraints**: *Maximum Length*: `2000` |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveDamageClassDescription } from 'pok-apilib';

const moveDamageClassDescription: MoveDamageClassDescription = {
  language: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  description: 'description6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

