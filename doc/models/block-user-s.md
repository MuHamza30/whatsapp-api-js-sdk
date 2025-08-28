
# Block User S

## Structure

`BlockUserS`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `blockUsers` | [`BlockUsers1`](../../doc/models/block-users-1.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": {
    "added_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

