
# Send Reply to Location Message Request

## Structure

`SendReplyToLocationMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `context` | [`Context`](../../doc/models/context.md) | Required | - |
| `type` | `string` | Required | - |
| `location` | [`Location`](../../doc/models/location.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "context": {
    "message_id": "<MSGID_OF_PREV_MSG>"
  },
  "type": "location",
  "location": {
    "latitude": "<LOCATION_LATITUDE>",
    "longitude": "<LOCATION_LONGITUDE>",
    "name": "<LOCATION_NAME>",
    "address": "<LOCATION_ADDRESS>"
  }
}
```

