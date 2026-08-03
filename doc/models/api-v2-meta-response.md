
# Api V2 Meta Response

*This model accepts additional fields of type unknown.*

## Structure

`ApiV2MetaResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deployDate` | `string \| null \| undefined` | Optional | - |
| `hash` | `string \| null \| undefined` | Optional | - |
| `tag` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { ApiV2MetaResponse } from 'pok-apilib';

const apiV2MetaResponse: ApiV2MetaResponse = {
  deployDate: 'deploy_date8',
  hash: 'hash0',
  tag: 'tag2',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

