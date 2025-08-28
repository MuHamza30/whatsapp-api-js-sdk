
# Parameters 8

## Structure

`Parameters8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceId` | `string` | Required | - |
| `type` | `string` | Required | - |
| `paymentType` | `string` | Required | - |
| `paymentConfiguration` | `string` | Required | - |
| `currency` | `string` | Required | - |
| `totalAmount` | [`TotalAmount`](../../doc/models/total-amount.md) | Required | - |
| `order` | [`Order2`](../../doc/models/order-2.md) | Required | - |

## Example (as JSON)

```json
{
  "reference_id": "unique-reference-id",
  "type": "digital-goods",
  "payment_type": "upi",
  "payment_configuration": "my-payment-config-name",
  "currency": "INR",
  "total_amount": {
    "value": 1100,
    "offset": 100
  },
  "order": {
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
}
```

