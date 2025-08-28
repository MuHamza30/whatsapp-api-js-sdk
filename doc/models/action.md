
# Action

## Structure

`Action`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `button` | `string` | Required | - |
| `sections` | [`Section[]`](../../doc/models/section.md) | Required | - |

## Example (as JSON)

```json
{
  "button": "<BUTTON_TEXT>",
  "sections": [
    {
      "title": "<LIST_SECTION_1_TITLE>",
      "rows": [
        {
          "id": "<LIST_SECTION_1_ROW_1_ID>",
          "title": "<SECTION_1_ROW_1_TITLE>",
          "description": "<SECTION_1_ROW_1_DESC>"
        },
        {
          "id": "<LIST_SECTION_1_ROW_2_ID>",
          "title": "<SECTION_1_ROW_2_TITLE>",
          "description": "<SECTION_1_ROW_2_DESC>"
        }
      ]
    },
    {
      "title": "<LIST_SECTION_2_TITLE>",
      "rows": [
        {
          "id": "<LIST_SECTION_2_ROW_1_ID>",
          "title": "<SECTION_2_ROW_1_TITLE>",
          "description": "<SECTION_2_ROW_1_DESC>"
        },
        {
          "id": "<LIST_SECTION_2_ROW_2_ID>",
          "title": "<SECTION_2_ROW_2_TITLE>",
          "description": "<SECTION_2_ROW_2_DESC>"
        }
      ]
    }
  ]
}
```

