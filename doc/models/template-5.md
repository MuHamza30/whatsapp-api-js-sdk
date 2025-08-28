
# Template 5

## Structure

`Template5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `language` | [`Language`](../../doc/models/language.md) | Required | - |
| `components` | [`Component19[]`](../../doc/models/component-19.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "<TEMPLATE_NAME>",
  "language": {
    "code": "en_US"
  },
  "components": [
    {
      "type": "button",
      "sub_type": "flow",
      "index": "0",
      "parameters": [
        {
          "type": "action",
          "action": {
            "flow_token": "<FLOW_TOKEN>",
            "flow_action_data": {
              "<CUSTOM_KEY>": "<CUSTOM_VALUE>"
            }
          }
        }
      ]
    }
  ]
}
```

