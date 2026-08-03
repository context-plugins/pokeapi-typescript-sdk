
# Characteristic Summary

*This model accepts additional fields of type unknown.*

## Structure

`CharacteristicSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { CharacteristicSummary } from 'pok-apilib';

const characteristicSummary: CharacteristicSummary = {
  url: 'url6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

