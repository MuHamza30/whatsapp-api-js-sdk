
# Component 4

## Structure

`Component4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `format` | `string \| undefined` | Optional | - |
| `text` | `string \| undefined` | Optional | - |
| `example` | [`Example \| undefined`](../../doc/models/example.md) | Optional | - |
| `buttons` | [`Button1[] \| undefined`](../../doc/models/button-1.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "TEXT",
  "text": "Fall Sale",
  "example": {
    "body_text": [
      [
        "body_text4",
        "body_text3",
        "body_text2"
      ],
      [
        "body_text4",
        "body_text3",
        "body_text2"
      ],
      [
        "body_text4",
        "body_text3",
        "body_text2"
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

