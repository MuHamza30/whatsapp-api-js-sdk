
# Item

## Structure

`Item`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `retailerId` | `string` | Required | - |
| `name` | `string` | Required | - |
| `amount` | [`Amount`](../../doc/models/amount.md) | Required | - |
| `saleAmount` | [`SaleAmount`](../../doc/models/sale-amount.md) | Required | - |
| `quantity` | `number` | Required | - |

## Example (as JSON)

```json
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
```

