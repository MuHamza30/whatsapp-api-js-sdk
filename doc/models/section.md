
# Section

## Structure

`Section`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string` | Required | - |
| `rows` | [`Row[]`](../../doc/models/row.md) | Required | - |

## Example (as JSON)

```json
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
}
```

