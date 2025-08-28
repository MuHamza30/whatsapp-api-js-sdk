
# Date Time

## Structure

`DateTime`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fallbackValue` | `string` | Required | - |
| `dayOfWeek` | `number` | Required | - |
| `year` | `number` | Required | - |
| `month` | `number` | Required | - |
| `dayOfMonth` | `number` | Required | - |
| `hour` | `number` | Required | - |
| `minute` | `number` | Required | - |
| `calendar` | `string` | Required | - |

## Example (as JSON)

```json
{
  "fallback_value": "February 25, 1977",
  "day_of_week": 5,
  "year": 1977,
  "month": 2,
  "day_of_month": 25,
  "hour": 15,
  "minute": 33,
  "calendar": "GREGORIAN"
}
```

