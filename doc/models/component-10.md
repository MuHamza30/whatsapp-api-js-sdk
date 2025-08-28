
# Component 10

## Structure

`Component10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `format` | `string \| undefined` | Optional | - |
| `text` | `string \| undefined` | Optional | - |
| `example` | [`Example4 \| undefined`](../../doc/models/example-4.md) | Optional | - |
| `buttons` | [`Button1[] \| undefined`](../../doc/models/button-1.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "TEXT",
  "text": "Forget something {{1}}?",
  "example": {
    "header_text": [
      "Pablo"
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

