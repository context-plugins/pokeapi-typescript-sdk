# Encounters

```ts
const encountersApi = new EncountersApi(client);
```

## Class Name

`EncountersApi`

## Methods

* [Encounter Method List](../../doc/controllers/encounters.md#encounter-method-list)
* [Encounter Method Retrieve](../../doc/controllers/encounters.md#encounter-method-retrieve)
* [Encounter Condition List](../../doc/controllers/encounters.md#encounter-condition-list)
* [Encounter Condition Retrieve](../../doc/controllers/encounters.md#encounter-condition-retrieve)
* [Encounter Condition Value List](../../doc/controllers/encounters.md#encounter-condition-value-list)
* [Encounter Condition Value Retrieve](../../doc/controllers/encounters.md#encounter-condition-value-retrieve)
* [Pokemon Encounters Retrieve](../../doc/controllers/encounters.md#pokemon-encounters-retrieve)


# Encounter Method List

Methods by which the player might can encounter Pokémon in the wild, e.g., walking in tall grass. Check out Bulbapedia for greater detail.

```ts
async encounterMethodList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedEncounterMethodSummaryList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return per page. |
| `offset` | `number \| undefined` | Query, Optional | The initial index from which to return the results. |
| `q` | `string \| undefined` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedEncounterMethodSummaryList`](../../doc/models/paginated-encounter-method-summary-list.md).

## Example Usage

```ts
try {
  const response = await encountersApi.encounterMethodList();

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Encounter Method Retrieve

Methods by which the player might can encounter Pokémon in the wild, e.g., walking in tall grass. Check out Bulbapedia for greater detail.

```ts
async encounterMethodRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<EncounterMethodDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`EncounterMethodDetail`](../../doc/models/encounter-method-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await encountersApi.encounterMethodRetrieve(id);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Encounter Condition List

Conditions which affect what pokemon might appear in the wild, e.g., day or night.

```ts
async encounterConditionList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedEncounterConditionSummaryList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return per page. |
| `offset` | `number \| undefined` | Query, Optional | The initial index from which to return the results. |
| `q` | `string \| undefined` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedEncounterConditionSummaryList`](../../doc/models/paginated-encounter-condition-summary-list.md).

## Example Usage

```ts
try {
  const response = await encountersApi.encounterConditionList();

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Encounter Condition Retrieve

Conditions which affect what pokemon might appear in the wild, e.g., day or night.

```ts
async encounterConditionRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<EncounterConditionDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`EncounterConditionDetail`](../../doc/models/encounter-condition-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await encountersApi.encounterConditionRetrieve(id);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Encounter Condition Value List

Encounter condition values are the various states that an encounter condition can have, i.e., time of day can be either day or night.

```ts
async encounterConditionValueList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedEncounterConditionValueSummaryList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return per page. |
| `offset` | `number \| undefined` | Query, Optional | The initial index from which to return the results. |
| `q` | `string \| undefined` | Query, Optional | > Only available locally and not at [pokeapi.co](https://pokeapi.co/docs/v2)<br>> Case-insensitive query applied on the `name` property. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedEncounterConditionValueSummaryList`](../../doc/models/paginated-encounter-condition-value-summary-list.md).

## Example Usage

```ts
try {
  const response = await encountersApi.encounterConditionValueList();

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Encounter Condition Value Retrieve

Encounter condition values are the various states that an encounter condition can have, i.e., time of day can be either day or night.

```ts
async encounterConditionValueRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<EncounterConditionValueDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`EncounterConditionValueDetail`](../../doc/models/encounter-condition-value-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await encountersApi.encounterConditionValueRetrieve(id);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Pokemon Encounters Retrieve

Handles Pokemon Encounters as a sub-resource.

```ts
async pokemonEncountersRetrieve(
  pokemonId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ApiV2PokemonEncountersResponse[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pokemonId` | `string` | Template, Required | **Constraints**: *Pattern*: `^\d+$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ApiV2PokemonEncountersResponse[]`](../../doc/models/api-v2-pokemon-encounters-response.md).

## Example Usage

```ts
const pokemonId = 'pokemon_id6';

try {
  const response = await encountersApi.pokemonEncountersRetrieve(pokemonId);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

