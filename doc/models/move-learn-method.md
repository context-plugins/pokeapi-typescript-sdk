
# Move Learn Method

*This model accepts additional fields of type unknown.*

## Structure

`MoveLearnMethod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `url` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveLearnMethod } from 'pok-apilib';

const moveLearnMethod: MoveLearnMethod = {
  name: 'level-up',
  url: 'https://pokeapi.co/api/v2/move-learn-method/1/',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

