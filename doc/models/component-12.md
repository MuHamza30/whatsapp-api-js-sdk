
# Component 12

## Structure

`Component12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `format` | `string \| undefined` | Optional | - |
| `example` | [`Example6 \| undefined`](../../doc/models/example-6.md) | Optional | - |
| `text` | `string \| undefined` | Optional | - |
| `buttons` | [`Button9[] \| undefined`](../../doc/models/button-9.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "IMAGE",
  "example": {
    "header_handle": [
      "4::aW..."
    ],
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
  "text": "text2",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6",
      "example": [
        "example8",
        "example9"
      ]
    },
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6",
      "example": [
        "example8",
        "example9"
      ]
    }
  ]
}
```

