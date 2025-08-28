
# Send Text Message With Preview URL Request

## Structure

`SendTextMessageWithPreviewURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `to` | `string` | Required | - |
| `text` | [`Text`](../../doc/models/text.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "text": {
    "preview_url": true,
    "body": "Please visit https://youtu.be/hpltvTEiRrY to inspire your day!"
  }
}
```

