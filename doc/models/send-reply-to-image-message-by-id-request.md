
# Send Reply to Image Message by ID Request

## Structure

`SendReplyToImageMessageByIDRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `context` | [`Context`](../../doc/models/context.md) | Required | - |
| `type` | `string` | Required | - |
| `image` | [`Image`](../../doc/models/image.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_PREV_MSG>"
  },
  "type": "image",
  "image": {
    "id": "<IMAGE_OBJECT_ID>"
  }
}
```

