
# Parameters 7

## Structure

`Parameters7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `referenceId` | `string` | Required | - |
| `order` | [`Order1`](../../doc/models/order-1.md) | Required | - |

## Example (as JSON)

```json
{
  "reference_id": "unique-reference-id-from-order-details-msg",
  "order": {
    "status": "processing",
    "description": "optional-text"
  }
}
```

