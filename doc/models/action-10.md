
# Action 10

## Structure

`Action10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `parameters` | [`Parameters5`](../../doc/models/parameters-5.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "flow",
  "parameters": {
    "flow_message_version": "3",
    "flow_action": "navigate",
    "flow_token": "<FLOW_TOKEN>",
    "flow_id": "{{Flow-ID}}",
    "flow_cta": "Open Flow!",
    "flow_action_payload": {
      "screen": "<SCREEN_ID>",
      "data": {
        "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
      }
    }
  }
}
```

