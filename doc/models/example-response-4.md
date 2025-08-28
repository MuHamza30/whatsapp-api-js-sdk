
# Example Response 4

## Structure

`ExampleResponse4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `components` | [`Component4[]`](../../doc/models/component-4.md) | Required | - |
| `language` | `string` | Required | - |
| `status` | `string` | Required | - |
| `category` | `string` | Required | - |
| `id` | `string` | Required | - |

## Example (as JSON)

```json
{
  "name": "2023_april_promo",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Fall Sale",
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
      "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
      "example": {
        "body_text": [
          [
            "Mark",
            "FALL25"
          ]
        ]
      },
      "format": "format2",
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
      "text": "Not interested in any of our sales? Tap Stop Promotions",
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
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "Stop promotions"
        }
      ],
      "format": "format2",
      "text": "text4",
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
      }
    }
  ],
  "language": "en_US",
  "status": "APPROVED",
  "category": "MARKETING",
  "id": "920070352646140"
}
```

