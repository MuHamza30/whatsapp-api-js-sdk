# Get Started

```ts
const getStartedController = new GetStartedController(client);
```

## Class Name

`GetStartedController`

## Methods

* [Subscribe to Your WABA](../../doc/controllers/get-started.md#subscribe-to-your-waba)
* [Get Phone Number ID](../../doc/controllers/get-started.md#get-phone-number-id)
* [Register Phone Number](../../doc/controllers/get-started.md#register-phone-number)
* [Send Test Message](../../doc/controllers/get-started.md#send-test-message)
* [Debug Access Token](../../doc/controllers/get-started.md#debug-access-token)


# Subscribe to Your WABA

To make sure you receive notifications for your account you need to subscribe your app to your WABA.

#### Response

If your request is successful, all Webhook events for the phone numbers under this account are sent to your configured Webhooks endpoint.

```ts
async subscribeToYourWABA(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SubscribeToYourWABA>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SubscribeToYourWABA`](../../doc/models/subscribe-to-your-waba.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await getStartedController.subscribeToYourWABA(wABAID);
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
  "success": "true"
}
```


# Get Phone Number ID

To send messages, you need to register the phone number you want to use. This is the business phone number we mentioned in [Set up Assets](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started#set-up-assets).

Before you can proceed to registration, you need to find that phone number’s ID.

#### Response

If the request is successful, the response includes all phone numbers connected to your WABA.

Save the ID for the phone number you want to register. For more information about this endpoint, see [Read Phone Numbers](https://developers.facebook.com/docs/whatsapp/business-management-api/phone-numbers).

#### Migration Exception

If you are migrating a phone number from the On-Premises API to the Cloud API, there are extra steps you need to perform before registering a phone number with the Cloud API. For more information regarding the full process, see [Migrate Between On-Premises and Cloud API](#79b8156b-8c83-4db9-94ac-dd9aaaa67390).

To get your phone number’s ID, make the following API call:

```ts
async getPhoneNumberID(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPhoneNumberID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPhoneNumberID`](../../doc/models/get-phone-number-id.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await getStartedController.getPhoneNumberID(wABAID);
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
      "verified_name": "Jasper's Market",
      "display_phone_number": "+1 631-555-5555",
      "id": "1906385232743451",
      "quality_rating": "GREEN"
    },
    {
      "verified_name": "Jasper's Ice Cream",
      "display_phone_number": "+1 631-555-5556",
      "id": "1913623884432103",
      "quality_rating": "NA"
    }
  ]
}
```


# Register Phone Number

With your phone number’s ID in hand, you can register it. In the registration API call, you perform two actions at the same time:

1. Register the phone.
2. Enable [two-step verification](https://faq.whatsapp.com/general/verification/about-two-step-verification) by setting a 6-digit registration code — you must set this code on your end. Save and memorize this code as it can be requested later. **Setting up two-factor authentication is a requirement to use the Cloud API.**

**Embedded Signup Users**

A phone number **must** be registered within 14 days after going through the Embedded Signup flow. If the phone number is not registered during that window, the phone number must go through the Embedded Signup flow again prior to registration.

```ts
async registerPhoneNumber(
  body: RegisterPhoneNumberRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RegisterPhoneNumber>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RegisterPhoneNumberRequest`](../../doc/models/register-phone-number-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RegisterPhoneNumber`](../../doc/models/register-phone-number.md).

## Example Usage

```ts
const body: RegisterPhoneNumberRequest = {
  messagingProduct: 'whatsapp',
  pin: '6-digit-pin',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await getStartedController.registerPhoneNumber(
    body,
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
  "success": "true"
}
```


# Send Test Message

```ts
async sendTestMessage(
  body: SendTestMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendTestMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTestMessageRequest`](../../doc/models/send-test-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendTestMessage`](../../doc/models/send-test-message.md).

## Example Usage

```ts
const body: SendTestMessageRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'hello_world',
    language: {
      code: 'en_US',
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await getStartedController.sendTestMessage(
    body,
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
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Debug Access Token

```ts
async debugAccessToken(
  inputToken: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `inputToken` | `string` | Query, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const inputToken = '{{User-Access-Token}}';

try {
  const { result, ...httpResponse } = await getStartedController.debugAccessToken(inputToken);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

