# Setup Endpoint Encryption

```ts
const setupEndpointEncryptionController = new SetupEndpointEncryptionController(client);
```

## Class Name

`SetupEndpointEncryptionController`

## Methods

* [Set Encryption Public Key](../../doc/controllers/setup-endpoint-encryption.md#set-encryption-public-key)
* [Get Encryption Public Key](../../doc/controllers/setup-endpoint-encryption.md#get-encryption-public-key)


# Set Encryption Public Key

Sets the public key that is used for encrypting the data channel requests

```ts
async setEncryptionPublicKey(
  businessPublicKey: string,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SetEncryptionPublicKey>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessPublicKey` | `string` | Form, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SetEncryptionPublicKey`](../../doc/models/set-encryption-public-key.md).

## Example Usage

```ts
const businessPublicKey = '-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKC\n...\n8QIDAQAB\n-----END PUBLIC KEY-----';

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await setupEndpointEncryptionController.setEncryptionPublicKey(
    businessPublicKey,
    phoneNumberID
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "success": true
}
```


# Get Encryption Public Key

```ts
async getEncryptionPublicKey(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetEncryptionPublicKey>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetEncryptionPublicKey`](../../doc/models/get-encryption-public-key.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await setupEndpointEncryptionController.getEncryptionPublicKey(phoneNumberID);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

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

