
# Send Reply With Reaction Message Request

## Structure

`SendReplyWithReactionMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `reaction` | [`Reaction`](../../doc/models/reaction.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "reaction",
  "reaction": {
    "message_id": "<WAM_ID>",
    "emoji": "<EMOJI>"
  }
}
```

