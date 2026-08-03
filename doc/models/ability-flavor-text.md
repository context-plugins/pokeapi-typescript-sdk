
# Ability Flavor Text

*This model accepts additional fields of type unknown.*

## Structure

`AbilityFlavorText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flavorText` | `string` | Required | - |
| `language` | [`LanguageSummary`](../../doc/models/language-summary.md) | Required | - |
| `versionGroup` | [`VersionGroupSummary`](../../doc/models/version-group-summary.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { AbilityFlavorText } from 'pok-apilib';

const abilityFlavorText: AbilityFlavorText = {
  flavorText: 'flavor_text4',
  language: {
    name: 'name2',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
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

