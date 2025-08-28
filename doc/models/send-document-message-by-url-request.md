
# Send Document Message by URL Request

## Structure

`SendDocumentMessageByURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `document` | [`Document2`](../../doc/models/document-2.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "document",
  "document": {
    "link": "<http(s)://document-url>",
    "caption": "<DOCUMENT_CAPTION_TEXT>"
  }
}
```

