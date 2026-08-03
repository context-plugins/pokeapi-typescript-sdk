# Machines

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

Find more info here: [https://bulbapedia.bulbagarden.net/wiki/TM](https://bulbapedia.bulbagarden.net/wiki/TM)

```ts
const machinesApi = new MachinesApi(client);
```

## Class Name

`MachinesApi`

## Methods

* [Machine List](../../doc/controllers/machines.md#machine-list)
* [Machine Retrieve](../../doc/controllers/machines.md#machine-retrieve)


# Machine List

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

```ts
async machineList(
  limit?: number,
  offset?: number,
  q?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaginatedMachineSummaryList>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaginatedMachineSummaryList`](../../doc/models/paginated-machine-summary-list.md).

## Example Usage

```ts
try {
  const response = await machinesApi.machineList();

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


# Machine Retrieve

Machines are the representation of items that teach moves to Pokémon. They vary from version to version, so it is not certain that one specific TM or HM corresponds to a single Machine.

```ts
async machineRetrieve(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MachineDetail>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | This parameter can be a string or an integer. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MachineDetail`](../../doc/models/machine-detail.md).

## Example Usage

```ts
const id = 'id0';

try {
  const response = await machinesApi.machineRetrieve(id);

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

