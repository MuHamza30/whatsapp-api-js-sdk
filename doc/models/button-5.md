
# Button 5

## Structure

`Button5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `otpType` | `string` | Required | - |
| `text` | `string` | Required | - |
| `autofillText` | `string` | Required | - |
| `packageName` | `string` | Required | - |
| `signatureHash` | `string` | Required | - |

## Example (as JSON)

```json
{
  "type": "OTP",
  "otp_type": "ONE_TAP",
  "text": "Copy Code",
  "autofill_text": "Autofill",
  "package_name": "com.example.luckyshrub",
  "signature_hash": "K8a%2FAINcGX7"
}
```

