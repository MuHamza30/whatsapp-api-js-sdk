
# Send Draft Flow by Name Request

## Structure

`SendDraftFlowByNameRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `to` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `type` | `string` | Required | - |
| `interactive` | [`Interactive6`](../../doc/models/interactive-6.md) | Required | - |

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
      "text": "Not shown in draft mode"
    },
    "body": {
      "text": "Not shown in draft mode"
    },
    "footer": {
      "text": "Not shown in draft mode"
    },
    "action": {
      "name": "flow",
      "parameters": {
        "flow_message_version": "3",
        "flow_action": "navigate",
        "flow_token": "<FLOW_TOKEN>",
        "flow_name": "{{Flow-Name}}",
        "flow_cta": "Not shown in draft mode",
        "mode": "draft",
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

