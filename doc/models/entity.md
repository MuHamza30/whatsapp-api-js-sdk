
# Entity

## Structure

`Entity`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entityType` | `string` | Required | - |
| `id` | `string` | Required | - |
| `canSendMessage` | `string` | Required | - |
| `errors` | [`Error[] \| undefined`](../../doc/models/error.md) | Optional | - |

## Example (as JSON)

```json
{
  "entity_type": "FLOW",
  "id": "flow-1",
  "can_send_message": "AVAILABLE",
  "errors": [
    {
      "error_code": 214,
      "error_description": "error_description2",
      "possible_solution": "possible_solution2"
    },
    {
      "error_code": 214,
      "error_description": "error_description2",
      "possible_solution": "possible_solution2"
    },
    {
      "error_code": 214,
      "error_description": "error_description2",
      "possible_solution": "possible_solution2"
    }
  ]
}
```

