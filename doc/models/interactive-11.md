
# Interactive 11

## Structure

`Interactive11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `action` | [`Action13`](../../doc/models/action-13.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "order_status",
  "body": {
    "text": "your-text-body-content"
  },
  "action": {
    "name": "review_order",
    "parameters": {
      "reference_id": "unique-reference-id-from-order-details-msg",
      "order": {
        "status": "processing",
        "description": "optional-text"
      }
    }
  }
}
```

