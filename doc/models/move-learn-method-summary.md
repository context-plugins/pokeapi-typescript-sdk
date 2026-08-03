
# Move Learn Method Summary

*This model accepts additional fields of type unknown.*

## Structure

`MoveLearnMethodSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveLearnMethodSummary } from 'pok-apilib';

const moveLearnMethodSummary: MoveLearnMethodSummary = {
  name: 'name6',
  url: 'url0',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

