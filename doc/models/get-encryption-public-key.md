
# Get Encryption Public Key

## Structure

`GetEncryptionPublicKey`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`Datum10[]`](../../doc/models/datum-10.md) | Required | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "business_public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqh...AQAB\n-----END PUBLIC KEY-----",
      "business_public_key_signature_status": "VALID"
    }
  ]
}
```

