
# Send Single Product Message

## Structure

`SendSingleProductMessage`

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
      "input": "+1-631-555-5555",
      "wa_id": "16315555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGFlaCGg0xcvAdgmZ9plHrf2Mh-o"
    }
  ]
}
```

