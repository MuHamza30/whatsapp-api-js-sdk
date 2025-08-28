
# Send Reply to Document Message by URL

## Structure

`SendReplyToDocumentMessageByURL`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `contacts` | [`Contact[]`](../../doc/models/contact.md) | Required | - |
| `messages` | [`Message[]`](../../doc/models/message.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```

