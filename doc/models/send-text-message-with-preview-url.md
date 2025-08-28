
# Send Text Message With Preview URL

## Structure

`SendTextMessageWithPreviewURL`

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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```

