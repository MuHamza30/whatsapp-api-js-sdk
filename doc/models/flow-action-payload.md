
# Flow Action Payload

## Structure

`FlowActionPayload`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `screen` | `string` | Required | - |
| `data` | [`Data`](../../doc/models/data.md) | Required | - |

## Example (as JSON)

```json
{
  "screen": "<SCREEN_ID>",
  "data": {
    "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
  }
}
```

