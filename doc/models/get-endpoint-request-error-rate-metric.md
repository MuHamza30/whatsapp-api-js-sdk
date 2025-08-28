
# Get Endpoint Request Error Rate Metric

## Structure

`GetEndpointRequestErrorRateMetric`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `metric` | [`Metric2`](../../doc/models/metric-2.md) | Required | - |

## Example (as JSON)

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

