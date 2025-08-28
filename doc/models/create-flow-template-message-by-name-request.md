
# Create Flow Template Message by Name Request

## Structure

`CreateFlowTemplateMessageByNameRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `language` | `string` | Required | - |
| `category` | `string` | Required | - |
| `components` | [`Component16[]`](../../doc/models/component-16.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "<TEMPLATE_NAME>",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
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
        },
        {
          "type": "type2",
          "text": "text2",
          "flow_name": "flow_name6",
          "navigate_screen": "navigate_screen8",
          "flow_action": "flow_action2"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "FLOW",
          "text": "Check out this offer!",
          "flow_name": "{{Flow-Name}}",
          "navigate_screen": "<SCREEN_ID>",
          "flow_action": "navigate"
        }
      ],
      "text": "text4"
    }
  ]
}
```

