
# Unblock User S Request

## Structure

`UnblockUserSRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `blockUsers` | [`BlockUsers2[]`](../../doc/models/block-users-2.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "block_users": [
    {
      "user": "{{Recipient-Phone-Number}}"
    }
  ]
}
```

