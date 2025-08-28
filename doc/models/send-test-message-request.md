
# Send Test Message Request

## Structure

`SendTestMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `template` | [`Template`](../../doc/models/template.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "type": "template",
  "template": {
    "name": "hello_world",
    "language": {
      "code": "en_US"
    }
  }
}
```

