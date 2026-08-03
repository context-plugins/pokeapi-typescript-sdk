
# Machine Summary

*This model accepts additional fields of type unknown.*

## Structure

`MachineSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MachineSummary } from 'pok-apilib';

const machineSummary: MachineSummary = {
  url: 'url2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

