
# Component 2

## Structure

`Component2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `parameters` | [`Parameter2[]`](../../doc/models/parameter-2.md) | Required | - |
| `subType` | `string \| undefined` | Optional | - |
| `index` | `string \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "type": "header",
  "parameters": [
    {
      "type": "image",
      "image": {
        "link": "http(s)://the-image-url"
      },
      "text": "text4",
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
      "payload": "payload0"
    }
  ],
  "sub_type": "sub_type2",
  "index": "index4"
}
```

