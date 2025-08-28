
# Update Business Profile

## Structure

`UpdateBusinessProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data10[]`](../../doc/models/data-10.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "business_profile": {
        "messaging_product": "whatsapp",
        "address": "<business-address>",
        "description": "<business-description>",
        "vertical": "<business-industry>",
        "about": "<profile-about-text>",
        "email": "<business-email>",
        "websites": [
          "https://website-1",
          "https://website-2"
        ],
        "profile_picture_url": "https://pps.whatsapp.net/...",
        "id": "<business-profile-id>"
      },
      "id": "<phone-number-id>"
    }
  ]
}
```

