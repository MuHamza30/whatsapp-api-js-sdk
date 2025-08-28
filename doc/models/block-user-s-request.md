
# Block User S Request

## Structure

`BlockUserSRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `blockUsers` | [`BlockUser[]`](../../doc/models/block-user.md) | Required | - |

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

