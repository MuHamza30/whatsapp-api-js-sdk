
# Override Callback URL Request

## Structure

`OverrideCallbackURLRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `overrideCallbackUri` | `string` | Required | - |
| `verifyToken` | `string` | Required | - |

## Example (as JSON)

```json
{
  "override_callback_uri": "<ALTERNATE_WEBHOOK_ENDPOINT_URL>",
  "verify_token": "<ALTERNATE_WEBOOK_ENDPOINT_VERIFICATION_TOKEN>"
}
```

