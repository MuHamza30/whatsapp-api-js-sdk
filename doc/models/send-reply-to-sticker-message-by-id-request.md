
# Send Reply to Sticker Message by ID Request

## Structure

`SendReplyToStickerMessageByIDRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `context` | [`Context`](../../doc/models/context.md) | Required | - |
| `type` | `string` | Required | - |
| `sticker` | [`Sticker`](../../doc/models/sticker.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
  },
  "type": "sticker",
  "sticker": {
    "id": "<MEDIA_OBJECT_ID>"
  }
}
```

