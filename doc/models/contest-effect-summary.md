
# Contest Effect Summary

*This model accepts additional fields of type unknown.*

## Structure

`ContestEffectSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ContestEffectSummary } from 'pok-apilib';

const contestEffectSummary: ContestEffectSummary = {
  url: 'url6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

