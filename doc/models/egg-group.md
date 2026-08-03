
# Egg Group

*This model accepts additional fields of type unknown.*

## Structure

`EggGroup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EggGroup } from 'pok-apilib';

const eggGroup: EggGroup = {
  name: 'monster',
  url: 'https://pokeapi.co/api/v2/egg-group/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

