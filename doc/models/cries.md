
# Cries

*This model accepts additional fields of type unknown.*

## Structure

`Cries`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `latest` | `string` | Required | - |
| `legacy` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
import { Cries } from 'pok-apilib';

const cries: Cries = {
  latest: 'https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/50.ogg',
  legacy: 'https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/legacy/50.ogg',
  additionalProperties: {
    'exampleAdditionalProperty': { 'key1': 'val1', 'key2': 'val2' }
  },
};
```

