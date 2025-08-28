
# Action 13

## Structure

`Action13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `parameters` | [`Parameters7`](../../doc/models/parameters-7.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "review_order",
  "parameters": {
    "reference_id": "unique-reference-id-from-order-details-msg",
    "order": {
      "status": "processing",
      "description": "optional-text"
    }
  }
}
```

