
# Baby Trigger For

*This model accepts additional fields of type unknown.*

## Structure

`BabyTriggerFor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { BabyTriggerFor } from 'pok-apilib';

const babyTriggerFor: BabyTriggerFor = {
  url: 'https://pokeapi.co/api/v2/evolution-chain/51/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

