
# Base Form

*This model accepts additional fields of type unknown.*

## Structure

`BaseForm`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { BaseForm } from 'pok-apilib';

const baseForm: BaseForm = {
  name: 'name4',
  url: 'url8',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

