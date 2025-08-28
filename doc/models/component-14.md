
# Component 14

## Structure

`Component14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `format` | `string \| undefined` | Optional | - |
| `example` | [`Example6 \| undefined`](../../doc/models/example-6.md) | Optional | - |
| `text` | `string \| undefined` | Optional | - |
| `buttons` | [`Button11[] \| undefined`](../../doc/models/button-11.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "HEADER",
  "format": "DOCUMENT",
  "example": {
    "header_handle": [
      "4::YXBwbGljYXRpb24vcGRm:ARZVv4zuogJMxmAdS3_6T4o_K4ll2806avA7rWpikisTzYPsXXUeKk0REjS-hIM1rYrizHD7rQXj951TKgUFblgd_BDWVROCwRkg9Vhjj-cHNQ:e:1681237341:634974688087057:100089620928913:ARa1ZDhwbLZM3EENeeg"
    ],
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
  "text": "text0",
  "buttons": [
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6"
    },
    {
      "type": "type2",
      "text": "text2",
      "phone_number": "phone_number0",
      "url": "url6"
    }
  ]
}
```

