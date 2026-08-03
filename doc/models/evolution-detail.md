
# Evolution Detail

*This model accepts additional fields of type unknown.*

## Structure

`EvolutionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `versionGroup` | [`VersionGroup`](../../doc/models/version-group.md) | Required | - |
| `isDefault` | `boolean` | Required | - |
| `gender` | [`Gender \| null`](../../doc/models/gender.md) | Required | - |
| `heldItem` | [`HeldItem \| null`](../../doc/models/held-item.md) | Required | - |
| `item` | [`Item \| null`](../../doc/models/item.md) | Required | - |
| `knownMove` | `unknown \| null` | Required | - |
| `knownMoveType` | `unknown \| null` | Required | - |
| `location` | [`Location \| null`](../../doc/models/location.md) | Required | - |
| `minAffection` | `number \| null` | Required | - |
| `minBeauty` | `number \| null` | Required | - |
| `minDamageTaken` | `number \| null` | Required | - |
| `minHappiness` | `number \| null` | Required | - |
| `minLevel` | `number \| null` | Required | - |
| `minMoveCount` | `number \| null` | Required | - |
| `minSteps` | `number \| null` | Required | - |
| `nearSpecialRock` | `boolean \| null` | Required | - |
| `needsMultiplayer` | `boolean \| null` | Required | - |
| `needsOverworldRain` | `boolean \| null` | Required | - |
| `partySpecies` | `string \| null` | Required | - |
| `partyType` | `string \| null` | Required | - |
| `relativePhysicalStats` | `string \| null` | Required | - |
| `timeOfDay` | `string` | Required | - |
| `tradeSpecies` | `string \| null` | Required | - |
| `trigger` | [`Trigger`](../../doc/models/trigger.md) | Required | - |
| `turnUpsideDown` | `boolean` | Required | - |
| `usedMove` | `unknown \| null` | Required | - |
| `region` | [`Region \| null`](../../doc/models/region.md) | Required | - |
| `baseForm` | [`BaseForm \| null`](../../doc/models/base-form.md) | Required | - |
| `evolvedForm` | [`EvolvedForm \| null`](../../doc/models/evolved-form.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolutionDetail } from 'pok-apilib';

const evolutionDetail: EvolutionDetail = {
  versionGroup: {
    name: '1',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  isDefault: false,
  gender: {
    name: '1',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  heldItem: {
    name: '1',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  item: {
    name: '1',
    url: 'url6',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  knownMove: { 'key1': 'val1', 'key2': 'val2' },
  knownMoveType: { 'key1': 'val1', 'key2': 'val2' },
  location: {
    name: 'name4',
    url: 'url8',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  minAffection: 10,
  minBeauty: 66,
  minDamageTaken: 208,
  minHappiness: 122,
  minLevel: 198,
  minMoveCount: 132,
  minSteps: 78,
  nearSpecialRock: false,
  needsMultiplayer: false,
  needsOverworldRain: false,
  partySpecies: 'party_species2',
  partyType: 'party_type4',
  relativePhysicalStats: 'relative_physical_stats0',
  timeOfDay: 'time_of_day6',
  tradeSpecies: 'trade_species4',
  trigger: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  turnUpsideDown: false,
  usedMove: { 'key1': 'val1', 'key2': 'val2' },
  region: {
    name: 'name6',
    url: 'url0',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  baseForm: {
    name: 'name8',
    url: 'url2',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  evolvedForm: {
    name: 'name0',
    url: 'url4',
    additionalProperties: {
      'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
    },
  },
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

