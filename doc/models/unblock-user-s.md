
# Unblock User S

## Structure

`UnblockUserS`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `blockUsers` | [`BlockUsers3`](../../doc/models/block-users-3.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": {
    "removed_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

