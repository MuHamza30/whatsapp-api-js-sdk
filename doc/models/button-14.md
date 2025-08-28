
# Button 14

## Structure

`Button14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string` | Required | - |
| `flowJson` | `string` | Required | - |
| `navigateScreen` | `string` | Required | - |
| `flowAction` | `string` | Required | - |

## Example (as JSON)

```json
{
  "type": "FLOW",
  "text": "Check out this offer!",
  "flow_json": "{\"version\":\"5.0\",\"screens\":[{\"id\":\"WELCOME_SCREEN\",\"layout\":{\"type\":\"SingleColumnLayout\",\"children\":[{\"type\":\"TextHeading\",\"text\":\"Hello World\"},{\"type\":\"Footer\",\"label\":\"Complete\",\"on-click-action\":{\"name\":\"complete\",\"payload\":{}}}]},\"title\":\"Welcome\",\"terminal\":true,\"success\":true,\"data\":{}}]}",
  "navigate_screen": "WELCOME_SCREEN",
  "flow_action": "navigate"
}
```

