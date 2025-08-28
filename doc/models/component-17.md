
# Component 17

## Structure

`Component17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string \| undefined` | Optional | - |
| `buttons` | [`Button14[] \| undefined`](../../doc/models/button-14.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_json": "flow_json6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

