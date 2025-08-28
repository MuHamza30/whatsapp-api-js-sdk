
# Get Blocked Users

## Structure

`GetBlockedUsers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data18[]`](../../doc/models/data-18.md) | Required | - |
| `paging` | [`Paging`](../../doc/models/paging.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "messaging_product": "whatsapp",
      "wa_id": "16505551234"
    }
  ],
  "paging": {
    "cursors": {
      "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD",
      "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD"
    }
  }
}
```

