
# Send Published Flow by Name Request

## Structure

`SendPublishedFlowByNameRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `to` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `type` | `string` | Required | - |
| `interactive` | [`Interactive8`](../../doc/models/interactive-8.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "recipient_type": "individual",
  "type": "interactive",
  "interactive": {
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
}
```

