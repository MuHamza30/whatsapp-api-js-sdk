
# Parameter 2

## Structure

`Parameter2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `image` | [`Image2 \| undefined`](../../doc/models/image-2.md) | Optional | - |
| `text` | `string \| undefined` | Optional | - |
| `currency` | [`Currency \| undefined`](../../doc/models/currency.md) | Optional | - |
| `dateTime` | [`DateTime \| undefined`](../../doc/models/date-time.md) | Optional | - |
| `payload` | `string \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "type": "image",
  "image": {
    "link": "http(s)://the-image-url"
  },
  "text": "text8",
  "currency": {
    "fallback_value": "fallback_value8",
    "code": "code8",
    "amount_1000": 144
  },
  "date_time": {
    "fallback_value": "fallback_value6",
    "day_of_week": 108,
    "year": 76,
    "month": 148,
    "day_of_month": 20,
    "hour": 190,
    "minute": 192,
    "calendar": "calendar8"
  },
  "payload": "payload4"
}
```

