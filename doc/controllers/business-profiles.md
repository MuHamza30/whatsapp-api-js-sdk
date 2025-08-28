# Business Profiles

```ts
const businessProfilesController = new BusinessProfilesController(client);
```

## Class Name

`BusinessProfilesController`

## Methods

* [Resumable Upload - Create an Upload Session](../../doc/controllers/business-profiles.md#resumable-upload---create-an-upload-session)
* [Resumable Upload - Upload File Data](../../doc/controllers/business-profiles.md#resumable-upload---upload-file-data)
* [Resumable Upload - Query File Upload Status](../../doc/controllers/business-profiles.md#resumable-upload---query-file-upload-status)
* [Get Business Profile](../../doc/controllers/business-profiles.md#get-business-profile)
* [Update Business Profile](../../doc/controllers/business-profiles.md#update-business-profile)


# Resumable Upload - Create an Upload Session

The Resumable Upload series of requests allow you to upload Profile Pictures to Meta so you can receive a handle to update these pictures in the Business Profile API. The Resumable Upload requests consist of the following:

* **Resumable Upload - Create an Upload Session**
* **Resumable Upload - Upload File Data**
* **Resumable Upload - Query File Upload Status**

To create a new upload session, make a **POST** call using the `/app/uploads` endpoint.

For more information, see [Create an Upload Session](https://developers.facebook.com/docs/graph-api/guides/upload#step-1--create-a-session).

**Response**  
The call returns a server-generated value that includes the session ID that you can use in later calls.

> Copy this value and Open the **Environment quick look** in Postman and paste it in the **CURRENT VALUE** for `Upload-ID`.

:information_source: **Note** This endpoint does not require authentication.

```ts
async resumableUploadCreateAnUploadSession(
  fileLength: string,
  fileType: string,
  fileName: string,
  authorization: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ResumableUploadCreateAnUploadSession>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileLength` | `string` | Query, Required | **Required**<br/>Specifies the size of your file in bytes. |
| `fileType` | `string` | Query, Required | **Required**<br/>Specifies the MIME type. Values are <ul><li>`image/jpeg`</li><li>`image/png`</li><li>`video/mp4`</li></ul> |
| `fileName` | `string` | Query, Required | **Optional**<br/>Specifies the file name you are using to create the session. |
| `authorization` | `string` | Header, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ResumableUploadCreateAnUploadSession`](../../doc/models/resumable-upload-create-an-upload-session.md).

## Example Usage

```ts
const fileLength = '<YOUR_FILE_LENGTH>';

const fileType = 'image/jpeg';

const fileName = 'myprofile.jpg';

const authorization = 'OAuth {{User-Access-Token}}';

try {
  const { result, ...httpResponse } = await businessProfilesController.resumableUploadCreateAnUploadSession(
    fileLength,
    fileType,
    fileName,
    authorization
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
  "id": "upload:MTphdHRhY2htZW50Ojlk2mJiZxUwLWV6MDUtNDIwMy05yTA3LWQ4ZDPmZGFkNTM0NT8=?sig=ARZqkGCA_uQMxC8nHKI"
}
```


# Resumable Upload - Upload File Data

To upload a profile picture to your business profile, make a **POST** call to the named endpoint {{Version}}/{{Upload-ID}}, where **Upload-ID** is the value you received from **Resumable Upload - Create an Upload Session**. This value should look like the following:

```json
"upload:MTphdHRhY2htZW50Ojlk2mJiZxUwLWV6MDUtNDIwMy05yTA3LWQ4ZDPmZGFkNTM0NT8=?sig=ARZqkGCA_uQMxC8nHKI"

```

The **`file_offset`** parameter **must** be included as an HTTP header. It will not work as a query parameter.

The access token must be included in an Authorization HTTP header. It cannot work as a query parameter.

For more information, see [Initiate Data Upload](https://developers.facebook.com/docs/graph-api/guides/upload#step-2--initiate-upload).

**Response**  
The call returns a handle that includes the session ID that you can use to update your profile picture using **Update Business Profile**.

:information_source: **Note** This endpoint does not require authentication.

```ts
async resumableUploadUploadFileData(
  fileOffset: number,
  authorization: string,
  file: FileWrapper,
  uploadID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ResumableUploadUploadFileData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileOffset` | `number` | Header, Required | Specifies the offset to start the upload. The offset value should always be `0`. |
| `authorization` | `string` | Header, Required | - |
| `file` | `FileWrapper` | Form, Required | - |
| `uploadID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ResumableUploadUploadFileData`](../../doc/models/resumable-upload-upload-file-data.md).

## Example Usage

```ts
const fileOffset = 0;

const authorization = 'OAuth {{User-Access-Token}}';

const file = new FileWrapper(fs.createReadStream('dummy_file'));

const uploadID = 'Upload-ID2';

try {
  const { result, ...httpResponse } = await businessProfilesController.resumableUploadUploadFileData(
    fileOffset,
    authorization,
    file,
    uploadID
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
  "h": "2:c2FtcGxlLm1wNA==:image/jpeg:GKAj0gAUCZmJ1voFADip2iIAAAAAbugbAAAA:e:1472075513:ARZ_3ybzrQqEaluMUdI"
}
```


# Resumable Upload - Query File Upload Status

You can query the status of an upload session by making a **GET** call to an endpoint that is named based on the **`Upload-ID`** that was returned through the **Resumable Upload - Create an Upload Session** request.

When uploading data, you **must include the access token as an HTTP header.**

**Example**

```bash
GET https://graph.facebook.com/v14.0/upload:MTphdHRhY2htZW50Ojlk2mJiZxUwLWV6MDUtNDIwMy05yTA3LWQ4ZDPmZGFkNTM0NT8=?sig=ARZqkGCA_uQMxC8nHKI HTTP/1.1
Authorization: OAuth {{USER_ACCESS_TOKEN}}

```

For more information, see [Query File Upload Status after an Interruption](https://developers.facebook.com/docs/graph-api/guides/upload#interruptions).

**Response**
The result will be a JSON-encoded ID and offset that looks like the following:

```json
{ "id": "upload:MTphdHRhY2htZW50Ojlk2mJiZxUwLWV6MDUtNDIwMy05yTA3LWQ4ZDPmZGFkNTM0NT8=?sig=ARZqkGCA_uQMxC8nHKI", "file_offset": 0 }
```

:information_source: **Note** This endpoint does not require authentication.

```ts
async resumableUploadQueryFileUploadStatus(
  cacheControl: string,
  authorization: string,
  uploadID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ResumableUploadQueryFileUploadStatus>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cacheControl` | `string` | Header, Required | - |
| `authorization` | `string` | Header, Required | - |
| `uploadID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ResumableUploadQueryFileUploadStatus`](../../doc/models/resumable-upload-query-file-upload-status.md).

## Example Usage

```ts
const cacheControl = 'no-cache';

const authorization = 'OAuth {{User-Access-Token}}';

const uploadID = 'Upload-ID2';

try {
  const { result, ...httpResponse } = await businessProfilesController.resumableUploadQueryFileUploadStatus(
    cacheControl,
    authorization,
    uploadID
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
  "id": "upload:MTphdHRhY2htZW50Ojlk2mJiZxUwLWV6MDUtNDIwMy05yTA3LWQ4ZDPmZGFkNTM0NT8=?sig=ARZqkGCA_uQMxC8nHKI",
  "file_offset": 0
}
```


# Get Business Profile

To get information about a business profile, make a **GET** call to the **`/{{Phone-Number-ID}}/whatsapp_business_profile`** endpoint. Within the **`whatsapp_business_profile`** request, you can specify what you want to know from the business.

## Fields

| Name                    | Description                          |
|-------------------------|--------------------------------------|
| **`messaging_product`** | **Required**.<br/>The messaging service used for the request. Always set the value to `"whatsapp"` if you are using WhatsApp for Business API.|
| **`address`**           | The address of the business. The maximum character limit for the string is 256. |
| **`description`** |Description of the business. The maximum character limit for the string is 256. |
| **`vertical`** | **Optional**. <br/>The industry type of the business. This can be either an empty string or one of the accepted values<br/><br/>**Values**: `UNDEFINED`, `OTHER`, `AUTO`, `BEAUTY`, `APPAREL`, `EDU`, `ENTERTAIN`, `EVENT_PLAN`, `FINANCE`, `GROCERY`, `GOVT`, `HOTEL`, `HEALTH`, `NONPROFIT`, `PROF_SERVICES`, `RETAIL`, `TRAVEL`, `RESTAURANT`, or `NOT_A_BIZ`.|
| **`about`** | **Optional**. <br/>The text to display in business profile's About section The max length for the string is 139 characters. The minimum length for the string is 1 character.<br/><br/>Rendered emojis are supported however their unicode values are not. Emoji unicode values must be Java- or JavaScript-escape encoded.|
| **`email`** | **Optional**. <br/>The contact email address (in valid email format) of the business. The maximum character limit for the string is 128 characters.|
| **`websites`** | **Optional**. <br/>The URLs associated with the business. For instance, a website, Facebook Page, or Instagram. You must include the http:// or https:// portion of the URL. There is a maximum of 2 websites with a maximum of 256 characters each. |
| **`profile_picture_handle`** | **Optional**. <br/>The handle of the profile picture generated from a call to the [Resumable Upload API](https://developers.facebook.com/docs/graph-api/guides/upload).|

<!-- grahamp 10262022: Removed table item:
| **`id`**                | **Required**.<br/>The ID of the business profile object. |-->


```ts
async getBusinessProfile(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetBusinessProfileID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetBusinessProfileID`](../../doc/models/get-business-profile-id.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await businessProfilesController.getBusinessProfile(phoneNumberID);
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
      "business_profile": {
        "messaging_product": "whatsapp",
        "address": "business-address",
        "description": "business-description",
        "vertical": "business-industry",
        "about": "profile-about-text",
        "email": "business-email",
        "websites": [
          "https://website-1",
          "https://website-2"
        ],
        "profile_picture_url": "<PROFILE_PICTURE_URL>"
      }
    }
  ]
}
```


# Update Business Profile

Update the business profile information such as the business description, email or address. To update your profile, make a **POST** call to **`/{{Phone-Number-ID}}/whatsapp_business_profile`**. In your request, you can include the parameters listed below.

It is recommended that you use **Resumable Upload - Create an Upload Session** to obtain an upload ID. Then use this upload ID in a call to **Resumable Upload - Upload File Data** to obtain the picture handle. This handle can be used for the **`profile_picture_handle`**.

## Request Parameters

| Name                    | Description                          |
|-------------------------|--------------------------------------|
| **`messaging_product`** | **Required**.<br/>The messaging service used for the request. Always set the value to `"whatsapp"` if you are using WhatsApp for Business API.|
| **`address`**           | **Optional**.<br/>The address of the business. The maximum character limit for the string is 256. |
| **`description`** | **Optional**.<br/>The description of the business. The maximum character limit for the string is 256. |
| **`vertical`** | **Optional**. <br/>The industry type of the business. This can be either an empty string or one of the accepted values.<br/><br/>**Values**: `UNDEFINED`, `OTHER`, `AUTO`, `BEAUTY`, `APPAREL`, `EDU`, `ENTERTAIN`, `EVENT_PLAN`, `FINANCE`, `GROCERY`, `GOVT`, `HOTEL`, `HEALTH`, `NONPROFIT`, `PROF_SERVICES`, `RETAIL`, `TRAVEL`, `RESTAURANT`, or `NOT_A_BIZ`.|
| **`about`** | **Optional**. <br/>The text to display in business profile's About section. The max length for the string is 139 characters. The minimum length for the string is 1 character. <br/><br/>Rendered emojis are supported however their unicode values are not. Emoji unicode values must be Java- or JavaScript-escape encoded.|
| **`email`** | **Optional**. <br/>The contact email address (in valid email format) of the business. The maximum character limit for the string is 128 characters.|
| **`websites`** | **Optional**. <br/>The URLs associated with the business. For instance, a website, Facebook Page, or Instagram. You must include the http:// or https:// portion of the URL. There is a maximum of 2 websites with a maximum of 256 characters each. |
| **`profile_picture_handle`** | **Optional**. <br/>The handle of the profile picture generated from a call to **Resumable Upload - Upload File Data**. For more information, see [Resumable Upload API](https://developers.facebook.com/docs/graph-api/guides/upload).|

## Delete Business Profile

To delete your business profile, you must [delete your phone number](https://developers.facebook.com/docs/whatsapp/phone-numbers#delete-phone-number-from-a-business-account).

```ts
async updateBusinessProfile(
  body: UpdateBusinessProfileRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateBusinessProfile>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateBusinessProfileRequest`](../../doc/models/update-business-profile-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateBusinessProfile`](../../doc/models/update-business-profile.md).

## Example Usage

```ts
const body: UpdateBusinessProfileRequest = {
  messagingProduct: 'whatsapp',
  address: '<business-address>',
  description: '<business-description>',
  vertical: '<business-industry>',
  about: '<profile-about-text>',
  email: '<business-email>',
  websites: [
    '<https://website-1>',
    '<https://website-2>'
  ],
  profilePictureHandle: '<IMAGE_HANDLE_ID>',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await businessProfilesController.updateBusinessProfile(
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
  "data": [
    {
      "business_profile": {
        "messaging_product": "whatsapp",
        "address": "<business-address>",
        "description": "<business-description>",
        "vertical": "<business-industry>",
        "about": "<profile-about-text>",
        "email": "<business-email>",
        "websites": [
          "https://website-1",
          "https://website-2"
        ],
        "profile_picture_url": "https://pps.whatsapp.net/...",
        "id": "<business-profile-id>"
      },
      "id": "<phone-number-id>"
    }
  ]
}
```

