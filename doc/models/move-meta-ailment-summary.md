
# Move Meta Ailment Summary

*This model accepts additional fields of type unknown.*

## Structure

`MoveMetaAilmentSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveMetaAilmentSummary } from 'pok-apilib';

const moveMetaAilmentSummary: MoveMetaAilmentSummary = {
  name: 'name4',
  url: 'url8',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

