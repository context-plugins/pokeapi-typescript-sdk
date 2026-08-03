
# Move Damage Class Summary

*This model accepts additional fields of type unknown.*

## Structure

`MoveDamageClassSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveDamageClassSummary } from 'pok-apilib';

const moveDamageClassSummary: MoveDamageClassSummary = {
  name: 'name8',
  url: 'url2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

