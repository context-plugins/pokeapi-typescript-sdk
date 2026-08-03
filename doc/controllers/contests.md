# Contests

```ts
const contestsApi = new ContestsApi(client);
```

## Class Name

`ContestsApi`

## Methods

* [Contest Type List](../../doc/controllers/contests.md#contest-type-list)
* [Contest Type Retrieve](../../doc/controllers/contests.md#contest-type-retrieve)
* [Contest Effect List](../../doc/controllers/contests.md#contest-effect-list)
* [Contest Effect Retrieve](../../doc/controllers/contests.md#contest-effect-retrieve)
* [Super Contest Effect List](../../doc/controllers/contests.md#super-contest-effect-list)
* [Super Contest Effect Retrieve](../../doc/controllers/contests.md#super-contest-effect-retrieve)


# Contest Type List

Contest types are categories judges used to weigh a Pokémon's condition in Pokémon contests. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Contest_condition) for greater detail.

```ts
async contestTypeList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedContestTypeSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedContestTypeSummaryList`](../../doc/models/paginated-contest-type-summary-list.md).

## Example Usage

```ts
try {
  const response = await contestsApi.contestTypeList();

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


# Contest Type Retrieve

Contest types are categories judges used to weigh a Pokémon's condition in Pokémon contests. Check out [Bulbapedia](http://bulbapedia.bulbagarden.net/wiki/Contest_condition) for greater detail.

```ts
async contestTypeRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ContestTypeDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ContestTypeDetail`](../../doc/models/contest-type-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await contestsApi.contestTypeRetrieve(id);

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


# Contest Effect List

Contest effects refer to the effects of moves when used in contests.

```ts
async contestEffectList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedContestEffectSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedContestEffectSummaryList`](../../doc/models/paginated-contest-effect-summary-list.md).

## Example Usage

```ts
try {
  const response = await contestsApi.contestEffectList();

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


# Contest Effect Retrieve

Contest effects refer to the effects of moves when used in contests.

```ts
async contestEffectRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ContestEffectDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ContestEffectDetail`](../../doc/models/contest-effect-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await contestsApi.contestEffectRetrieve(id);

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


# Super Contest Effect List

Super contest effects refer to the effects of moves when used in super contests.

```ts
async superContestEffectList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedSuperContestEffectSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedSuperContestEffectSummaryList`](../../doc/models/paginated-super-contest-effect-summary-list.md).

## Example Usage

```ts
try {
  const response = await contestsApi.superContestEffectList();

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


# Super Contest Effect Retrieve

Super contest effects refer to the effects of moves when used in super contests.

```ts
async superContestEffectRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SuperContestEffectDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SuperContestEffectDetail`](../../doc/models/super-contest-effect-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await contestsApi.superContestEffectRetrieve(id);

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

