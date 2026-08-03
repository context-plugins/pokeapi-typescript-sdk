
# Version Detail

Should have a link to Version Group info but the Circular
dependency and compilation order fight eachother and I'm
not sure how to add anything other than a hyperlink

*This model accepts additional fields of type unknown.*

## Structure

`VersionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`VersionName[]`](../../doc/models/version-name.md) | Required, Read-only | - |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { VersionDetail } from 'pok-apilib';

const versionDetail: VersionDetail = {
  id: 232,
  name: 'name2',
  names: [
    {
      name: 'name0',
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  versionGroup: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

