# Location

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number](https://bulbapedia.bulbagarden.net/wiki/List_of_locations_by_index_number)

```ts
const locationApi = new LocationApi(client);
```

## Class Name

`LocationApi`

## Methods

* [Location List](../../doc/controllers/location.md#location-list)
* [Location Retrieve](../../doc/controllers/location.md#location-retrieve)
* [Location Area List](../../doc/controllers/location.md#location-area-list)
* [Location Area Retrieve](../../doc/controllers/location.md#location-area-retrieve)
* [Pal Park Area List](../../doc/controllers/location.md#pal-park-area-list)
* [Pal Park Area Retrieve](../../doc/controllers/location.md#pal-park-area-retrieve)
* [Region List](../../doc/controllers/location.md#region-list)
* [Region Retrieve](../../doc/controllers/location.md#region-retrieve)


# Location List

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

```ts
async locationList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedLocationSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedLocationSummaryList`](../../doc/models/paginated-location-summary-list.md).

## Example Usage

```ts
try {
  const response = await locationApi.locationList();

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


# Location Retrieve

Locations that can be visited within the games. Locations make up sizable portions of regions, like cities or routes.

```ts
async locationRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LocationDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LocationDetail`](../../doc/models/location-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await locationApi.locationRetrieve(id);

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


# Location Area List

Location areas are sections of areas, such as floors in a building or cave. Each area has its own set of possible Pokémon encounters.

```ts
async locationAreaList(
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedLocationAreaSummaryList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `limit` | `number \| undefined` | Query, Optional | Number of results to return per page. |
| `offset` | `number \| undefined` | Query, Optional | The initial index from which to return the results. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedLocationAreaSummaryList`](../../doc/models/paginated-location-area-summary-list.md).

## Example Usage

```ts
try {
  const response = await locationApi.locationAreaList();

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


# Location Area Retrieve

Location areas are sections of areas, such as floors in a building or cave. Each area has its own set of possible Pokémon encounters.

```ts
async locationAreaRetrieve(
  id: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LocationAreaDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `number` | Template, Required | A unique integer value identifying this location area. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LocationAreaDetail`](../../doc/models/location-area-detail.md).

## Example Usage

```ts
const id = 112;

try {
  const response = await locationApi.locationAreaRetrieve(id);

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


# Pal Park Area List

Areas used for grouping Pokémon encounters in Pal Park. They're like habitats that are specific to Pal Park.

```ts
async palParkAreaList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedPalParkAreaSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedPalParkAreaSummaryList`](../../doc/models/paginated-pal-park-area-summary-list.md).

## Example Usage

```ts
try {
  const response = await locationApi.palParkAreaList();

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


# Pal Park Area Retrieve

Areas used for grouping Pokémon encounters in Pal Park. They're like habitats that are specific to Pal Park.

```ts
async palParkAreaRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PalParkAreaDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PalParkAreaDetail`](../../doc/models/pal-park-area-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await locationApi.palParkAreaRetrieve(id);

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


# Region List

A region is an organized area of the Pokémon world. Most often, the main difference between regions is the species of Pokémon that can be encountered within them.

```ts
async regionList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedRegionSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedRegionSummaryList`](../../doc/models/paginated-region-summary-list.md).

## Example Usage

```ts
try {
  const response = await locationApi.regionList();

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


# Region Retrieve

A region is an organized area of the Pokémon world. Most often, the main difference between regions is the species of Pokémon that can be encountered within them.

```ts
async regionRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RegionDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RegionDetail`](../../doc/models/region-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await locationApi.regionRetrieve(id);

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

