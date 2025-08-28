
# Component 19

## Structure

`Component19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `subType` | `string` | Required | - |
| `index` | `string` | Required | - |
| `parameters` | [`Parameters6[]`](../../doc/models/parameters-6.md) | Required | - |

## Example (as JSON)

```json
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
```

