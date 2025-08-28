
# Send Reply to Sticker Message by URL Request

## Structure

`SendReplyToStickerMessageByURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `context` | [`Context`](../../doc/models/context.md) | Required | - |
| `type` | `string` | Required | - |
| `sticker` | [`Sticker2`](../../doc/models/sticker-2.md) | Required | - |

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
    "link": "<http(s)://sticker-url>"
  }
}
```

