
# Send Video Message by ID Request

## Structure

`SendVideoMessageByIDRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `video` | [`Video`](../../doc/models/video.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "video",
  "video": {
    "caption": "<VIDEO_CAPTION_TEXT>",
    "id": "<VIDEO_OBJECT_ID>"
  }
}
```

