
# Update Business Profile Request

## Structure

`UpdateBusinessProfileRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `messagingProduct` | `string` | Required | - |
| `address` | `string` | Required | - |
| `description` | `string` | Required | - |
| `vertical` | `string` | Required | - |
| `about` | `string` | Required | - |
| `email` | `string` | Required | - |
| `websites` | `string[]` | Required | - |
| `profilePictureHandle` | `string` | Required | - |

## Example (as JSON)

```json
{
  "messaging_product": "whatsapp",
  "address": "<business-address>",
  "description": "<business-description>",
  "vertical": "<business-industry>",
  "about": "<profile-about-text>",
  "email": "<business-email>",
  "websites": [
    "<https://website-1>",
    "<https://website-2>"
  ],
  "profile_picture_handle": "<IMAGE_HANDLE_ID>"
}
```

