
# Interactive 5

## Structure

`Interactive5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `action` | [`Action5`](../../doc/models/action-5.md) | Required | - |
| `footer` | [`Footer`](../../doc/models/footer.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "catalog_message",
  "body": {
    "text": "Hello! Thanks for your interest. Ordering is easy. Just visit our catalog and add items to purchase."
  },
  "action": {
    "name": "catalog_message",
    "parameters": {
      "thumbnail_product_retailer_id": "2lc20305pt"
    }
  },
  "footer": {
    "text": "Best grocery deals on WhatsApp!"
  }
}
```

