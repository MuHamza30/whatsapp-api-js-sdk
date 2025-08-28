
# Button 13

## Structure

`Button13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string` | Required | - |
| `flowName` | `string` | Required | - |
| `navigateScreen` | `string` | Required | - |
| `flowAction` | `string` | Required | - |

## Example (as JSON)

```json
{
  "type": "FLOW",
  "text": "Check out this offer!",
  "flow_name": "{{Flow-Name}}",
  "navigate_screen": "<SCREEN_ID>",
  "flow_action": "navigate"
}
```

