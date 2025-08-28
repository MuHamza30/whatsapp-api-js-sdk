
# Order 2

## Structure

`Order2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `string` | Required | - |
| `items` | [`Item[]`](../../doc/models/item.md) | Required | - |
| `subtotal` | [`Subtotal`](../../doc/models/subtotal.md) | Required | - |
| `tax` | [`Tax`](../../doc/models/tax.md) | Required | - |
| `shipping` | [`Shipping`](../../doc/models/shipping.md) | Required | - |
| `discount` | [`Discount`](../../doc/models/discount.md) | Required | - |

## Example (as JSON)

```json
{
  "status": "pending",
  "items": [
    {
      "retailer_id": "1234567",
      "name": "bread",
      "amount": {
        "value": 1500,
        "offset": 100
      },
      "sale_amount": {
        "value": 1000,
        "offset": 100
      },
      "quantity": 1
    }
  ],
  "subtotal": {
    "value": 1000,
    "offset": 100
  },
  "tax": {
    "value": 100,
    "offset": 100,
    "description": "optional_text"
  },
  "shipping": {
    "value": 100,
    "offset": 100,
    "description": "optional_text"
  },
  "discount": {
    "value": 100,
    "offset": 100,
    "description": "optional_text",
    "discount_program_name": "optional_text"
  }
}
```

