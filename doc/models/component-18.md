
# Component 18

## Structure

`Component18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string \| undefined` | Optional | - |
| `buttons` | [`Button15[] \| undefined`](../../doc/models/button-15.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_id": "flow_id2",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    },
    {
      "type": "type2",
      "text": "text2",
      "flow_id": "flow_id2",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

