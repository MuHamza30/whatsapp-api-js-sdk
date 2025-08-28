
# Interactive 2

## Structure

`Interactive2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `action` | [`Action2`](../../doc/models/action-2.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "button",
  "body": {
    "text": "<BUTTON_TEXT>"
  },
  "action": {
    "buttons": [
      {
        "type": "reply",
        "reply": {
          "id": "<UNIQUE_BUTTON_ID_1>",
          "title": "<BUTTON_TITLE_1>"
        }
      },
      {
        "type": "reply",
        "reply": {
          "id": "<UNIQUE_BUTTON_ID_2>",
          "title": "<BUTTON_TITLE_2>"
        }
      }
    ]
  }
}
```

