
# Experience

*This model accepts additional fields of type unknown.*

## Structure

`Experience`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `level` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `experience` | `number` | Required | **Constraints**: `>= -2147483648`, `<= 2147483647` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Experience } from 'pok-apilib';

const experience: Experience = {
  level: 230,
  experience: 0,
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

