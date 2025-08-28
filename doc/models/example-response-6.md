
# Example Response 6

## Structure

`ExampleResponse6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Datum7[]`](../../doc/models/datum-7.md) | Required | - |
| `paging` | [`Paging`](../../doc/models/paging.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "name": "hello_world",
      "previous_category": "ACCOUNT_UPDATE",
      "components": [
        {
          "type": "HEADER",
          "format": "TEXT",
          "text": "Hello World",
          "example": {
            "body_text": [
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ]
            ]
          },
          "buttons": [
            {
              "type": "type2",
              "text": "text2"
            },
            {
              "type": "type2",
              "text": "text2"
            }
          ]
        },
        {
          "type": "BODY",
          "text": "Welcome and congratulations!! This message demonstrates your ability to send a message notification from WhatsApp Business Platform’s Cloud API. Thank you for taking the time to test with us.",
          "format": "format2",
          "example": {
            "body_text": [
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ]
            ]
          },
          "buttons": [
            {
              "type": "type2",
              "text": "text2"
            },
            {
              "type": "type2",
              "text": "text2"
            }
          ]
        },
        {
          "type": "FOOTER",
          "text": "WhatsApp Business API Team",
          "format": "format2",
          "example": {
            "body_text": [
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ],
              [
                "body_text4",
                "body_text3",
                "body_text2"
              ]
            ]
          },
          "buttons": [
            {
              "type": "type2",
              "text": "text2"
            },
            {
              "type": "type2",
              "text": "text2"
            }
          ]
        }
      ],
      "language": "en_US",
      "status": "APPROVED",
      "category": "MARKETING",
      "id": "1192339204654487"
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

