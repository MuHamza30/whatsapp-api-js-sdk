
# Action 12

## Structure

`Action12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceId` | `string` | Required | - |
| `type` | `string` | Required | - |
| `paymentType` | `string` | Required | - |
| `paymentConfiguration` | `string` | Required | - |
| `currency` | `string` | Required | - |
| `totalAmount` | [`TotalAmount`](../../doc/models/total-amount.md) | Required | - |
| `order` | [`Order`](../../doc/models/order.md) | Required | - |

## Example (as JSON)

```json
{
  "reference_id": "unique-reference-id",
  "type": "digital-goods",
  "payment_type": "p2m-lite:stripe",
  "payment_configuration": "my-payment-config-name",
  "currency": "SGD",
  "total_amount": {
    "value": 1000,
    "offset": 100
  },
  "order": {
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
}
```

