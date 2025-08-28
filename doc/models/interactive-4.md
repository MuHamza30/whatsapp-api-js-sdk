
# Interactive 4

## Structure

`Interactive4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `header` | [`Header`](../../doc/models/header.md) | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `footer` | [`Footer`](../../doc/models/footer.md) | Required | - |
| `action` | [`Action4`](../../doc/models/action-4.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "product_list",
  "header": {
    "type": "<HEADER_TYPE>",
    "text": "<YOUR_TEXT_HEADER_CONTENT>"
  },
  "body": {
    "text": "<YOUR_TEXT_BODY_CONTENT>"
  },
  "footer": {
    "text": "<YOUR_TEXT_FOOTER_CONTENT>"
  },
  "action": {
    "catalog_id": "146265584024623",
    "sections": [
      {
        "title": "<SECTION1_TITLE>",
        "product_items": [
          {
            "product_retailer_id": "<YOUR_PRODUCT1_SKU_IN_CATALOG>"
          },
          {
            "product_retailer_id": "<YOUR_SECOND_PRODUCT1_SKU_IN_CATALOG>"
          }
        ]
      },
      {
        "title": "<SECTION2_TITLE>",
        "product_items": [
          {
            "product_retailer_id": "<YOUR_PRODUCT2_SKU_IN_CATALOG>"
          },
          {
            "product_retailer_id": "<YOUR_SECOND_PRODUCT2_SKU_IN_CATALOG>"
          }
        ]
      }
    ]
  }
}
```

