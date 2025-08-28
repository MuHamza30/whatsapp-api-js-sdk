
# Send Catalog Template Message Request

## Structure

`SendCatalogTemplateMessageRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `recipientType` | `string` | Required | - |
| `to` | `string` | Required | - |
| `type` | `string` | Required | - |
| `template` | [`Template4`](../../doc/models/template-4.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "{{Recipient-Phone-Number}}",
  "type": "template",
  "template": {
    "name": "intro_catalog_offer",
    "language": {
      "code": "en_US"
    },
    "components": [
      {
        "type": "body",
        "parameters": [
          {
            "type": "text",
            "text": "100",
            "action": {
              "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
            }
          },
          {
            "type": "text",
            "text": "400",
            "action": {
              "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
            }
          },
          {
            "type": "text",
            "text": "3",
            "action": {
              "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
            }
          }
        ],
        "sub_type": "sub_type8",
        "index": 158
      },
      {
        "type": "button",
        "sub_type": "CATALOG",
        "index": 0,
        "parameters": [
          {
            "type": "action",
            "action": {
              "thumbnail_product_retailer_id": "2lc20305pt"
            },
            "text": "text4"
          }
        ]
      }
    ]
  }
}
```

