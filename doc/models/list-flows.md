
# List Flows

## Structure

`ListFlows`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Datum8[]`](../../doc/models/datum-8.md) | Required | - |
| `paging` | [`Paging`](../../doc/models/paging.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "my first flow",
      "status": "DRAFT",
      "categories": [
        "SIGN_UP"
      ],
      "validation_errors": [],
      "id": "flow-1"
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIUnpPVXRnY3BPN19rTVItOG51T291YURjV3BaeXRXU29adDVreS04ekhSNl9YWTlfdmN3SHlyTEk1a2FRdnlWanBqM1FuQm1uZAHhfYl9UMTNCYjM3MWV3",
      "after": "QVFIUjBrRUs5QVJuUDhDSmZARMlc2dXRYNXBmMjMtRUt3SmFlbk9PRk43azdiN1VQaW1HcnRkejFzZATNoNDdTdGVWMDhjamVvY25HWnI4WjIzX0hYSk40NHhB"
    }
  }
}
```

