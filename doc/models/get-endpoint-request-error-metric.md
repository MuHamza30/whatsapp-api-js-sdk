
# Get Endpoint Request Error Metric

## Structure

`GetEndpointRequestErrorMetric`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `metric` | [`Metric`](../../doc/models/metric.md) | Required | - |

## Example (as JSON)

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

