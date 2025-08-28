
# Send Published Flow by Name

## Structure

`SendPublishedFlowByName`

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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```

