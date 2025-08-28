
# Send Video Message by URL Request

## Structure

`SendVideoMessageByURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `video` | [`Video2`](../../doc/models/video-2.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "video",
  "video": {
    "link": "<http(s)://video-url>",
    "caption": "<VIDEO_CAPTION_TEXT>"
  }
}
```

