
# Move Meta Category Summary

*This model accepts additional fields of type unknown.*

## Structure

`MoveMetaCategorySummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveMetaCategorySummary } from 'pok-apilib';

const moveMetaCategorySummary: MoveMetaCategorySummary = {
  name: 'name0',
  url: 'url4',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

