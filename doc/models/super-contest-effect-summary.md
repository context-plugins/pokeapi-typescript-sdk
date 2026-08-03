
# Super Contest Effect Summary

*This model accepts additional fields of type unknown.*

## Structure

`SuperContestEffectSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { SuperContestEffectSummary } from 'pok-apilib';

const superContestEffectSummary: SuperContestEffectSummary = {
  url: 'url4',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

