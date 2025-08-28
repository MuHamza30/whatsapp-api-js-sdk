
# Component 7

## Structure

`Component7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `addSecurityRecommendation` | `boolean \| undefined` | Optional | - |
| `codeExpirationMinutes` | `number \| undefined` | Optional | - |
| `buttons` | [`Button4[] \| undefined`](../../doc/models/button-4.md) | Optional | - |

## Example (as JSON)

```json
{
  "type": "BODY",
  "add_security_recommendation": true,
  "code_expiration_minutes": 184,
  "buttons": [
    {
      "type": "type2",
      "otp_type": "otp_type4",
      "text": "text2"
    }
  ]
}
```

