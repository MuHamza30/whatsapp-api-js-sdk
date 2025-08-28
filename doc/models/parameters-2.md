
# Parameters 2

## Structure

`Parameters2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowMessageVersion` | `string` | Required | - |
| `flowAction` | `string` | Required | - |
| `flowToken` | `string` | Required | - |
| `flowName` | `string` | Required | - |
| `flowCta` | `string` | Required | - |
| `mode` | `string` | Required | - |
| `flowActionPayload` | [`FlowActionPayload`](../../doc/models/flow-action-payload.md) | Required | - |

## Example (as JSON)

```json
{
  "flow_message_version": "3",
  "flow_action": "navigate",
  "flow_token": "<FLOW_TOKEN>",
  "flow_name": "{{Flow-Name}}",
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

