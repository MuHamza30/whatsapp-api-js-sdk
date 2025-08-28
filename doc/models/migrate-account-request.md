
# Migrate Account Request

## Structure

`MigrateAccountRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `pin` | `string` | Required | - |
| `backup` | [`Backup`](../../doc/models/backup.md) | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "pin": "6-digit-pin",
  "backup": {
    "data": "backup_data",
    "password": "password"
  }
}
```

