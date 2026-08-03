
# Evolved Form

*This model accepts additional fields of type unknown.*

## Structure

`EvolvedForm`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolvedForm } from 'pok-apilib';

const evolvedForm: EvolvedForm = {
  name: 'name6',
  url: 'url0',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

