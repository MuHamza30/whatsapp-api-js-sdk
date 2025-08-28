
# Metric

## Structure

`Metric`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `granularity` | `string` | Required | - |
| `name` | `string` | Required | - |
| `dataPoints` | [`DataPoint[]`](../../doc/models/data-point.md) | Required | - |

## Example (as JSON)

```json
{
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
```

