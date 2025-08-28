
# Parameters 3

## Structure

`Parameters3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowMessageVersion` | `string` | Required | - |
| `flowAction` | `string` | Required | - |
| `flowToken` | `string` | Required | - |
| `flowId` | `string` | Required | - |
| `flowCta` | `string` | Required | - |
| `mode` | `string` | Required | - |
| `flowActionPayload` | [`FlowActionPayload`](../../doc/models/flow-action-payload.md) | Required | - |

## Example (as JSON)

```json
{
  "flow_message_version": "3",
  "flow_action": "navigate",
  "flow_token": "<FLOW_TOKEN>",
  "flow_id": "{{Flow-ID}}",
  "flow_cta": "Not shown in draft mode",
  "mode": "draft",
  "flow_action_payload": {
    "screen": "<SCREEN_ID>",
    "data": {
      "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
    }
  }
}
```

