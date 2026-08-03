# Evolution

Evolution is a process in which a Pokémon changes into a different species of Pokémon.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/Evolution](https://bulbapedia.bulbagarden.net/wiki/Evolution)

```ts
const evolutionApi = new EvolutionApi(client);
```

## Class Name

`EvolutionApi`

## Methods

* [Evolution Chain List](../../doc/controllers/evolution.md#evolution-chain-list)
* [Evolution Chain Retrieve](../../doc/controllers/evolution.md#evolution-chain-retrieve)
* [Evolution Trigger List](../../doc/controllers/evolution.md#evolution-trigger-list)
* [Evolution Trigger Retrieve](../../doc/controllers/evolution.md#evolution-trigger-retrieve)


# Evolution Chain List

Evolution chains are essentially family trees. They start with the lowest stage within a family and detail evolution conditions for each as well as Pokémon they can evolve into up through the hierarchy.

```ts
async evolutionChainList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedEvolutionChainSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedEvolutionChainSummaryList`](../../doc/models/paginated-evolution-chain-summary-list.md).

## Example Usage

```ts
try {
  const response = await evolutionApi.evolutionChainList();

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


# Evolution Chain Retrieve

Evolution chains are essentially family trees. They start with the lowest stage within a family and detail evolution conditions for each as well as Pokémon they can evolve into up through the hierarchy.

```ts
async evolutionChainRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<EvolutionChainDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`EvolutionChainDetail`](../../doc/models/evolution-chain-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await evolutionApi.evolutionChainRetrieve(id);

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


# Evolution Trigger List

Evolution triggers are the events and conditions that cause a Pokémon to evolve. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Methods_of_evolution) for greater detail.

```ts
async evolutionTriggerList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedEvolutionTriggerSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedEvolutionTriggerSummaryList`](../../doc/models/paginated-evolution-trigger-summary-list.md).

## Example Usage

```ts
try {
  const response = await evolutionApi.evolutionTriggerList();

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


# Evolution Trigger Retrieve

Evolution triggers are the events and conditions that cause a Pokémon to evolve. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Methods_of_evolution) for greater detail.

```ts
async evolutionTriggerRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<EvolutionTriggerDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`EvolutionTriggerDetail`](../../doc/models/evolution-trigger-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await evolutionApi.evolutionTriggerRetrieve(id);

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

