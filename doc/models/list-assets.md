
# List Assets

## Structure

`ListAssets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Datum9[]`](../../doc/models/datum-9.md) | Required | - |
| `paging` | [`Paging`](../../doc/models/paging.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "flow.json",
      "asset_type": "FLOW_JSON",
      "download_url": "https://scontent.xx.fbcdn.net/m1/v/t0.57323-24/An_Hq0jnfJ..."
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIU...",
      "after": "QVFIU..."
    }
  }
}
```

