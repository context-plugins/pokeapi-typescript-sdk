
# Evolution Chain Summary

*This model accepts additional fields of type unknown.*

## Structure

`EvolutionChainSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required, Read-only | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { EvolutionChainSummary } from 'pok-apilib';

const evolutionChainSummary: EvolutionChainSummary = {
  url: 'url6',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

