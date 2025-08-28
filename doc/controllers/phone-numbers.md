# Phone Numbers

```ts
const phoneNumbersController = new PhoneNumbersController(client);
```

## Class Name

`PhoneNumbersController`

## Methods

* [Get Phone Numbers](../../doc/controllers/phone-numbers.md#get-phone-numbers)
* [Get Phone Number by ID](../../doc/controllers/phone-numbers.md#get-phone-number-by-id)
* [Get Display Name Status Beta](../../doc/controllers/phone-numbers.md#get-display-name-status-beta)
* [Get Phone Numbers With Filtering Beta](../../doc/controllers/phone-numbers.md#get-phone-numbers-with-filtering-beta)
* [Request Verification Code](../../doc/controllers/phone-numbers.md#request-verification-code)
* [Verify Code](../../doc/controllers/phone-numbers.md#verify-code)
* [Set Two-Step Verification Code](../../doc/controllers/phone-numbers.md#set-two-step-verification-code)


# Get Phone Numbers

This API returns all phone numbers in a WhatsApp Business Account specified by the **`{{WABA-ID}}`** value. Get the **`id`** value for the phone number you want to use to send messages with WhatsApp Business Cloud API.

#### Response Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`verified_name`**         | The verified name associated with the phone number.  |
| **`display_phone_number`**  | The string representation of the phone number.       |
| **`id`**                    | The ID associated with the phone number.                            |
| **`quality_rating`**        | The quality rating of the phone number based on how messages have been received by recipients in recent days. Valid values are: <br/><ul><li>**`Green`**: High Quality</li><li>**`Yellow`**: Medium Quality</li><li>**`Red`**: Low Quality</li><li>**`NA`**: Quality has not been determined</li></ul>  <br/>For more information relating to quality rating, see [About WhatsApp Business Account Message Quality Rating](https://www.facebook.com/business/help/896873687365001).                     |

```ts
async getPhoneNumbers(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPhoneNumbers>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPhoneNumbers`](../../doc/models/get-phone-numbers.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await phoneNumbersController.getPhoneNumbers(wABAID);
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


# Get Phone Number by ID

When you query all the phone numbers for a WhatsApp Business Account, each phone number has an **`id`**. You can directly query for a phone number using this **`id`**.

#### Response Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`verified_name`**         | The verified name associated with the phone number.  |
| **`display_phone_number`**  | The string representation of the phone number.       |
| **`id`**                    | The ID associated with the phone number.                            |
| **`quality_rating`**        | The quality rating of the phone number based on how messages have been received by recipients in recent days. Valid values are: <br/><ul><li>**`Green`**: High Quality</li><li>**`Yellow`**: Medium Quality</li><li>**`Red`**: Low Quality</li><li>**`NA`**: Quality has not been determined</li></ul>  <br/>For more information relating to quality rating, see [About WhatsApp Business Account Message Quality Rating](https://www.facebook.com/business/help/896873687365001).                     |

```ts
async getPhoneNumberByID(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPhoneNumberByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPhoneNumberByID`](../../doc/models/get-phone-number-by-id.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await phoneNumbersController.getPhoneNumberByID(phoneNumberID);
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
  "verified_name": "Jasper's Market",
  "display_phone_number": "+1 631-555-5555",
  "id": "1906385232743451",
  "quality_rating": "GREEN"
}
```


# Get Display Name Status Beta

Include **`fields=name_status`** as a query string parameter to get the status of a display name associated with a specific phone number. This field is currently in beta and not available to all developers.

```ts
async getDisplayNameStatusBeta(
  fields: string,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetDisplayNameStatusBeta>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | The status of a display name associated with a specific phone number. The **`name_status`** value can be one of the following:<br><br>* `APPROVED`: The name has been approved. You can download your certificate now.<br>* `AVAILABLE_WITHOUT_REVIEW`: The certificate for the phone is available and display name is ready to use without review.<br>* `DECLINED`: The name has not been approved. You cannot download your certificate.<br>* `EXPIRED`: Your certificate has expired and can no longer be downloaded.<br>* `PENDING_REVIEW`: Your name request is under review. You cannot download your certificate.<br>  NONE: No certificate is available. |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetDisplayNameStatusBeta`](../../doc/models/get-display-name-status-beta.md).

## Example Usage

```ts
const fields = 'name_status';

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await phoneNumbersController.getDisplayNameStatusBeta(
    fields,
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
  "id": "105954558954427",
  "name_status": "AVAILABLE_WITHOUT_REVIEW"
}
```


# Get Phone Numbers With Filtering Beta

- Guide: [Filter Phone Numbers](https://developers.facebook.com/docs/whatsapp/business-management-api/manage-phone-numbers#filter-phone-numbers)
- Endpoint reference: [WhatsApp Business Account > Phone Numbers](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/phone_numbers/)

```ts
async getPhoneNumbersWithFilteringBeta(
  fields: string,
  filtering: Filtering[],
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `filtering` | [`Filtering[]`](../../doc/models/filtering.md) | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const fields = 'id,is_official_business_account,display_phone_number,verified_name';

const filtering: Filtering[] = [
  {
    field: 'account_mode',
    operator: 'EQUAL',
    value: 'SANDBOX',
  }
];

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await phoneNumbersController.getPhoneNumbersWithFilteringBeta(
    fields,
    filtering,
    wABAID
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


# Request Verification Code

You need to verify the phone number you want to use to send messages to your customers. Phone numbers must be verified through SMS/voice call. The verification process can be done through the Graph API calls specified below.

To verify a phone number using Graph API, make a **POST** request to **`{{PHONE_NUMBER_ID}}/request_code`**. In your call, include your chosen verification method and locale. You need to authenticate yourself using **{{User-Access-Token}}** (This is automatically done for you in the **`Request Verification Code`** request).

#### Request Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`code_method`**         | **Required**.<br/>Specifies the method for verification. Supported options are: `SMS` or `VOICE`.  |
| **`locale`**         | **Required**.<br/>Specifies your locale. For instance: `"en_US"`.  |

#### Response

After a successful call to **`Request Verification Code`**, you will receive your verification code via the method you selected in **`code_method`**. To finish the verification process, you need to use the [**`Verify Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify) request.

```ts
async requestVerificationCode(
  body: RequestVerificationCodeRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RequestVerificationCode>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RequestVerificationCodeRequest`](../../doc/models/request-verification-code-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RequestVerificationCode`](../../doc/models/request-verification-code.md).

## Example Usage

```ts
const body: RequestVerificationCodeRequest = {
  codeMethod: 'SMS',
  locale: 'en_US',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await phoneNumbersController.requestVerificationCode(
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
  "success": true
}
```


# Verify Code

After you received a SMS or Voice request code from [**`Request Verification Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify), you need to verify the code that was sent to you. To verify this code, make a **POST** request to **`{{PHONE_NUMBER_ID}}/verify_code`** that includes the code as a parameter.

#### Request Parameters

| Name                  | Description                 |
|-----------------------|-----------------------------|
| **`code`**<br/>type: Numeric String | **Required**.<br/>The code you received after calling [**`Request Verification Code`**](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#verify)(**`{{PHONE_NUMBER_ID}}/request_code`**).  |

```ts
async verifyCode(
  body: VerifyCodeRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<VerifyCode>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`VerifyCodeRequest`](../../doc/models/verify-code-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`VerifyCode`](../../doc/models/verify-code.md).

## Example Usage

```ts
const body: VerifyCodeRequest = {
  code: '<your-requested-code>',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await phoneNumbersController.verifyCode(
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
  "success": true
}
```


# Set Two-Step Verification Code

You can use this endpoint to change two-step verification code associated with your account.
After you change the verification code, future requests like changing the name, must use the new code.

**You set up two-factor verification and [register a phone number](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/registration#register-phone) in the same API call.**

You must use the parameters listed below to change two-step verification

## Parameters

| Name          |  Description   |
|-------------- |--------------- |
| **`pin`**   | **Required**.<br/> A 6-digit PIN you want to use for two-step verification. |

```ts
async setTwoStepVerificationCode(
  body: SetTwoStepVerificationCodeRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SetTwoStepVerificationCode>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetTwoStepVerificationCodeRequest`](../../doc/models/set-two-step-verification-code-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SetTwoStepVerificationCode`](../../doc/models/set-two-step-verification-code.md).

## Example Usage

```ts
const body: SetTwoStepVerificationCodeRequest = {
  pin: '<6-digit-pin>',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await phoneNumbersController.setTwoStepVerificationCode(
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
  "success": true
}
```

