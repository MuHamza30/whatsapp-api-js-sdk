
# Send Typing Indicator and Read Receipt Request

## Structure

`SendTypingIndicatorAndReadReceiptRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `status` | `string` | Required | - |
| `messageId` | `string` | Required | - |
| `typingIndicator` | [`TypingIndicator`](../../doc/models/typing-indicator.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "status": "read",
  "message_id": "<WHATSAPP_MESSAGE_ID>",
  "typing_indicator": {
    "type": "text"
  }
}
```

