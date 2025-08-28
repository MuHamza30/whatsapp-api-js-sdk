
# Interactive 8

## Structure

`Interactive8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `header` | [`Header`](../../doc/models/header.md) | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `footer` | [`Footer`](../../doc/models/footer.md) | Required | - |
| `action` | [`Action9`](../../doc/models/action-9.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "flow",
  "header": {
    "type": "text",
    "text": "<HEADER_TEXT>"
  },
  "body": {
    "text": "<BODY_TEXT>"
  },
  "footer": {
    "text": "<FOOTER_TEXT>"
  },
  "action": {
    "name": "flow",
    "parameters": {
      "flow_message_version": "3",
      "flow_action": "navigate",
      "flow_token": "<FLOW_TOKEN>",
      "flow_name": "{{Flow-Name}}",
      "flow_cta": "Open Flow!",
      "flow_action_payload": {
        "screen": "<SCREEN_ID>",
        "data": {
          "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
        }
      }
    }
  }
}
```

