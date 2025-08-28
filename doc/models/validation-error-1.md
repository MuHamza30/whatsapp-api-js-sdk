
# Validation Error 1

## Structure

`ValidationError1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | `string` | Required | - |
| `errorType` | `string` | Required | - |
| `message` | `string` | Required | - |
| `lineStart` | `number` | Required | - |
| `lineEnd` | `number` | Required | - |
| `columnStart` | `number` | Required | - |
| `columnEnd` | `number` | Required | - |

## Example (as JSON)

```json
{
  "error": "INVALID_PROPERTY",
  "error_type": "JSON_SCHEMA_ERROR",
  "message": "The property \"initial-text\" cannot be specified at \"$root/screens/0/layout/children/2/children/0\".",
  "line_start": 46,
  "line_end": 46,
  "column_start": 17,
  "column_end": 30
}
```

