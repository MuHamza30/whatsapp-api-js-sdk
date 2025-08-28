
# Send Sticker Message by URL Request

## Structure

`SendStickerMessageByURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `sticker` | [`Sticker2`](../../doc/models/sticker-2.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "sticker",
  "sticker": {
    "link": "<http(s)://sticker-url>"
  }
}
```

