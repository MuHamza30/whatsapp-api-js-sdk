
# Send Sample Shipping Confirmation Template Request

## Structure

`SendSampleShippingConfirmationTemplateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `template` | [`Template7`](../../doc/models/template-7.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "to": "{{Recipient-Phone-Number}}",
  "type": "template",
  "template": {
    "name": "sample_shipping_confirmation",
    "language": {
      "code": "en_US",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "2"
          }
        ]
      }
    ]
  }
}
```

