
# Metric 2

## Structure

`Metric2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `granularity` | `string` | Required | - |
| `name` | `string` | Required | - |
| `dataPoints` | [`DataPoint2[]`](../../doc/models/data-point-2.md) | Required | - |

## Example (as JSON)

```json
{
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
```

