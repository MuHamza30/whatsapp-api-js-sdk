
# Template 7

## Structure

`Template7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `language` | [`Language7`](../../doc/models/language-7.md) | Required | - |
| `components` | [`Component20[]`](../../doc/models/component-20.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "sample_shipping_confirmation",
  "language": {
    "code": "en_US",
    "policy": "deterministic"
  },
  "components": [
    {
      "type": "body",
      "parameters": [
        {
          "type": "text",
          "text": "2"
        }
      ]
    }
  ]
}
```

