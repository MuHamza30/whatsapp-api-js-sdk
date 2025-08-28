
# Send Document Message by ID Request

## Structure

`SendDocumentMessageByIDRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `document` | [`Document`](../../doc/models/document.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "document",
  "document": {
    "id": "<DOCUMENT_OBJECT_ID>",
    "caption": "<DOCUMENT_CAPTION_TO_SEND>",
    "filename": "<DOCUMENT_FILENAME>"
  }
}
```

