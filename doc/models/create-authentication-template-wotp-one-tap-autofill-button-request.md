
# Create Authentication Template WOTP One Tap Autofill Button Request

## Structure

`CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | - |
| `language` | `string` | Required | - |
| `category` | `string` | Required | - |
| `components` | [`Component8[]`](../../doc/models/component-8.md) | Required | - |

## Example (as JSON)

```json
{
  "name": "authentication_code_autofill_button",
  "language": "en_US",
  "category": "AUTHENTICATION",
  "components": [
    {
      "type": "BODY",
      "add_security_recommendation": true,
      "code_expiration_minutes": 242,
      "buttons": [
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2",
          "autofill_text": "autofill_text0",
          "package_name": "package_name2",
          "signature_hash": "signature_hash6"
        },
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2",
          "autofill_text": "autofill_text0",
          "package_name": "package_name2",
          "signature_hash": "signature_hash6"
        }
      ]
    },
    {
      "type": "FOOTER",
      "code_expiration_minutes": 10,
      "add_security_recommendation": false,
      "buttons": [
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2",
          "autofill_text": "autofill_text0",
          "package_name": "package_name2",
          "signature_hash": "signature_hash6"
        },
        {
          "type": "type2",
          "otp_type": "otp_type4",
          "text": "text2",
          "autofill_text": "autofill_text0",
          "package_name": "package_name2",
          "signature_hash": "signature_hash6"
        }
      ]
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "OTP",
          "otp_type": "ONE_TAP",
          "text": "Copy Code",
          "autofill_text": "Autofill",
          "package_name": "com.example.luckyshrub",
          "signature_hash": "K8a%2FAINcGX7"
        }
      ],
      "add_security_recommendation": false,
      "code_expiration_minutes": 242
    }
  ]
}
```

