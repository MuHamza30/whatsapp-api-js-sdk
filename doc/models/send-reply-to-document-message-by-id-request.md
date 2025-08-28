
# Send Reply to Document Message by ID Request

## Structure

`SendReplyToDocumentMessageByIDRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `context` | [`Context`](../../doc/models/context.md) | Required | - |
| `type` | `string` | Required | - |
| `document` | [`Document`](../../doc/models/document.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>"
  },
  "type": "document",
  "document": {
    "id": "<DOCUMENT_OBJECT_ID>",
    "caption": "<DOCUMENT_CAPTION_TO_SEND>",
    "filename": "<DOCUMENT_FILENAME>"
  }
}
```

