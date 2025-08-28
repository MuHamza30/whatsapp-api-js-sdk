
# Component 8

## Structure

`Component8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `addSecurityRecommendation` | `boolean \| undefined` | Optional | - |
| `codeExpirationMinutes` | `number \| undefined` | Optional | - |
| `buttons` | [`Button5[] \| undefined`](../../doc/models/button-5.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "BODY",
  "add_security_recommendation": true,
  "code_expiration_minutes": 238,
  "buttons": [
    {
      "type": "type2",
      "otp_type": "otp_type4",
      "text": "text2",
      "autofill_text": "autofill_text0",
      "package_name": "package_name2",
      "signature_hash": "signature_hash6"
    }
  ]
}
```

