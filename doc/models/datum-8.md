
# Datum 8

## Structure

`Datum8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `status` | `string` | Required | - |
| `categories` | `string[]` | Required | - |
| `validationErrors` | [`Datum8ValidationErrors[]`](../../doc/models/containers/datum-8-validation-errors.md) | Required | This is Array of a container for one-of cases. |
| `id` | `string` | Required | - |

## Example (as JSON)

```json
{
  "name": "my first flow",
  "status": "DRAFT",
  "categories": [
    "SIGN_UP"
  ],
  "validation_errors": [],
  "id": "flow-1"
}
```

