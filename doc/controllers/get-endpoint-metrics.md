# Get Endpoint Metrics

```ts
const getEndpointMetricsController = new GetEndpointMetricsController(client);
```

## Class Name

`GetEndpointMetricsController`

## Methods

* [Get Endpoint Request Count Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-count-metric)
* [Get Endpoint Request Error Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-error-metric)
* [Get Endpoint Request Error Rate Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-error-rate-metric)
* [Get Endpoint Request Latencies Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-request-latencies-metric)
* [Get Endpoint Availability Metric](../../doc/controllers/get-endpoint-metrics.md#get-endpoint-availability-metric)


# Get Endpoint Request Count Metric

Can request specific fields by enabling the \`fields\` query param

```ts
async getEndpointRequestCountMetric(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEndpointRequestCountMetric>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEndpointRequestCountMetric`](../../doc/models/get-endpoint-request-count-metric.md).

## Example Usage

```ts
const fields = 'metric.name(ENDPOINT_REQUEST_COUNT).granularity(DAY).since(2024-01-28).until(2024-01-30)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await getEndpointMetricsController.getEndpointRequestCountMetric(
    fields,
    flowID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_REQUEST_COUNT",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "value",
            "value": 138
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "value",
            "value": 361
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Request Error Metric

Can request specific fields by enabling the \`fields\` query param

```ts
async getEndpointRequestErrorMetric(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEndpointRequestErrorMetric>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEndpointRequestErrorMetric`](../../doc/models/get-endpoint-request-error-metric.md).

## Example Usage

```ts
const fields = 'metric.name(ENDPOINT_REQUEST_ERROR).granularity(DAY).since(2024-01-28).until(2024-01-30)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await getEndpointMetricsController.getEndpointRequestErrorMetric(
    fields,
    flowID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_REQUEST_ERROR",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "timeout_error",
            "value": 25
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "timeout_error",
            "value": 64
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Request Error Rate Metric

Can request specific fields by enabling the \`fields\` query param

```ts
async getEndpointRequestErrorRateMetric(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEndpointRequestErrorRateMetric>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEndpointRequestErrorRateMetric`](../../doc/models/get-endpoint-request-error-rate-metric.md).

## Example Usage

```ts
const fields = 'metric.name(ENDPOINT_REQUEST_ERROR_RATE).granularity(LIFETIME).since(2024-01-28).until(2024-01-30)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await getEndpointMetricsController.getEndpointRequestErrorRateMetric(
    fields,
    flowID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "LIFETIME",
    "name": "ENDPOINT_REQUEST_ERROR_RATE",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "value",
            "value": 0.12625250501002
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Request Latencies Metric

Can request specific fields by enabling the \`fields\` query param

```ts
async getEndpointRequestLatenciesMetric(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEndpointRequestLatenciesMetric>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEndpointRequestLatenciesMetric`](../../doc/models/get-endpoint-request-latencies-metric.md).

## Example Usage

```ts
const fields = 'metric.name(ENDPOINT_REQUEST_LATENCY_SECONDS_CEIL).granularity(DAY).since(2024-01-28).until(2024-01-30)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await getEndpointMetricsController.getEndpointRequestLatenciesMetric(
    fields,
    flowID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_REQUEST_LATENCY_SECONDS_CEIL",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "1",
            "value": 106
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "1",
            "value": 328
          },
          {
            "key": "2",
            "value": 2
          }
        ]
      }
    ]
  }
}
```


# Get Endpoint Availability Metric

Can request specific fields by enabling the \`fields\` query param

```ts
async getEndpointAvailabilityMetric(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEndpointAvailabilityMetric>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEndpointAvailabilityMetric`](../../doc/models/get-endpoint-availability-metric.md).

## Example Usage

```ts
const fields = 'metric.name(ENDPOINT_AVAILABILITY).granularity(DAY).since(2024-01-28).until(2024-01-30)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await getEndpointMetricsController.getEndpointAvailabilityMetric(
    fields,
    flowID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "flow-1",
  "metric": {
    "granularity": "DAY",
    "name": "ENDPOINT_AVAILABILITY",
    "data_points": [
      {
        "timestamp": "2024-01-28T08:00:00+0000",
        "data": [
          {
            "key": "succeeded",
            "value": 713
          },
          {
            "key": "failed",
            "value": 335
          }
        ]
      },
      {
        "timestamp": "2024-01-29T08:00:00+0000",
        "data": [
          {
            "key": "succeeded",
            "value": 623
          },
          {
            "key": "failed",
            "value": 2
          }
        ]
      }
    ]
  }
}
```

