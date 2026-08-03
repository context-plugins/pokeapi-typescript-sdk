
# Move Learn Method Detail

*This model accepts additional fields of type unknown.*

## Structure

`MoveLearnMethodDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Required, Read-only | - |
| `name` | `string` | Required | **Constraints**: *Maximum Length*: `200` |
| `names` | [`MoveLearnMethodName[]`](../../doc/models/move-learn-method-name.md) | Required, Read-only | - |
| `descriptions` | [`MoveLearnMethodDescription[]`](../../doc/models/move-learn-method-description.md) | Required, Read-only | - |
| `versionGroups` | [`VersionGroup[]`](../../doc/models/version-group.md) | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { MoveLearnMethodDetail } from 'pok-apilib';

const moveLearnMethodDetail: MoveLearnMethodDetail = {
  id: 248,
  name: 'name0',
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
  descriptions: [
    {
      language: {
        name: 'name2',
        url: 'url6',
        additionalProperties: {
          'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
        },
      },
      description: 'description8',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  versionGroups: [
    {
      name: '1',
      url: 'url0',
      additionalProperties: {
        'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
      },
    }
  ],
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

