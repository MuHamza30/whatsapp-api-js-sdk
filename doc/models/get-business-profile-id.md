
# Get Business Profile ID

## Structure

`GetBusinessProfileID`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Data9[]`](../../doc/models/data-9.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "business_profile": {
        "messaging_product": "whatsapp",
        "address": "business-address",
        "description": "business-description",
        "vertical": "business-industry",
        "about": "profile-about-text",
        "email": "business-email",
        "websites": [
          "https://website-1",
          "https://website-2"
        ],
        "profile_picture_url": "<PROFILE_PICTURE_URL>"
      }
    }
  ]
}
```

