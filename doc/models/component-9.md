
# Component 9

## Structure

`Component9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string \| undefined` | Optional | - |
| `example` | [`Example \| undefined`](../../doc/models/example.md) | Optional | - |
| `buttons` | [`Button1[] \| undefined`](../../doc/models/button-1.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "BODY",
  "text": "Now shop for your favourite products right here on WhatsApp! Get Rs {{1}} off on all orders above {{2}}Rs! Valid for your first {{3}} orders placed on WhatsApp!",
  "example": {
    "body_text": [
      [
        "100",
        "400",
        "3"
      ]
    ]
  },
  "buttons": [
    {
      "type": "type2",
      "text": "text2"
    },
    {
      "type": "type2",
      "text": "text2"
    },
    {
      "type": "type2",
      "text": "text2"
    }
  ]
}
```

