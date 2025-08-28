
# Template 8

## Structure

`Template8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `language` | [`Language7`](../../doc/models/language-7.md) | Required | - |
| `components` | [`Component21[]`](../../doc/models/component-21.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "sample_issue_resolution",
  "language": {
    "code": "en_US",
    "policy": "deterministic"
  },
  "components": [
    {
      "type": "body",
      "parameters": [
        {
          "type": "text",
          "text": "*Mr. Jones*"
        }
      ],
      "sub_type": "sub_type8",
      "index": 158
    },
    {
      "type": "button",
      "sub_type": "quick_reply",
      "index": 0,
      "parameters": [
        {
          "type": "text",
          "text": "Yes"
        }
      ]
    },
    {
      "type": "button",
      "sub_type": "quick_reply",
      "index": 1,
      "parameters": [
        {
          "type": "text",
          "text": "No"
        }
      ]
    }
  ]
}
```

