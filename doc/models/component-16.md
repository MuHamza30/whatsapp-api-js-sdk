
# Component 16

## Structure

`Component16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `text` | `string \| undefined` | Optional | - |
| `buttons` | [`Button13[] \| undefined`](../../doc/models/button-13.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "body",
  "text": "Check out this new offer",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "flow_name": "flow_name6",
      "navigate_screen": "navigate_screen8",
      "flow_action": "flow_action2"
    }
  ]
}
```

