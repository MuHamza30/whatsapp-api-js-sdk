
# Order

## Structure

`Order`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `string` | Required | - |
| `items` | [`Item[]`](../../doc/models/item.md) | Required | - |
| `subtotal` | [`Subtotal`](../../doc/models/subtotal.md) | Required | - |
| `tax` | [`Tax`](../../doc/models/tax.md) | Required | - |
| `shipping` | [`Shipping`](../../doc/models/shipping.md) | Required | - |
| `discount` | [`Discount`](../../doc/models/discount.md) | Required | - |
| `catalogId` | `string` | Required | - |
| `expiration` | [`Expiration`](../../doc/models/expiration.md) | Required | - |

## Example (as JSON)

```json
{
  "status": "pending",
  "items": [
    {
      "retailer_id": "1234567",
      "name": "bread",
      "amount": {
        "value": 10000,
        "offset": 100
      },
      "sale_amount": {
        "value": 100,
        "offset": 100
      },
      "quantity": 1
    }
  ],
  "subtotal": {
    "value": 20000,
    "offset": 100
  },
  "tax": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text"
  },
  "shipping": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text"
  },
  "discount": {
    "value": 1000,
    "offset": 100,
    "description": "optional_text",
    "discount_program_name": "optional_text"
  },
  "catalog_id": "optional-catalog_id",
  "expiration": {
    "timestamp": "utc_timestamp_in_seconds",
    "description": "cancellation-explanation"
  }
}
```

