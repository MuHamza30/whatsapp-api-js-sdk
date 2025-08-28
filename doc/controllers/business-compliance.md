# Business Compliance

```ts
const businessComplianceController = new BusinessComplianceController(client);
```

## Class Name

`BusinessComplianceController`

## Methods

* [Get India-Based Business Compliance Info](../../doc/controllers/business-compliance.md#get-india-based-business-compliance-info)
* [Add India-Based Business Compliance Info](../../doc/controllers/business-compliance.md#add-india-based-business-compliance-info)


# Get India-Based Business Compliance Info

```ts
async getIndiaBasedBusinessComplianceInfo(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SampleResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SampleResponse`](../../doc/models/sample-response.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await businessComplianceController.getIndiaBasedBusinessComplianceInfo(phoneNumberID);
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
      "entity_name": "Lucky Shrub",
      "entity_type": "Partnership",
      "is_registered": true,
      "grievance_officer_details": {
        "name": "Chandravati P.",
        "email": "chandravati@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "customer_care_details": {
        "email": "support@luckyshrub.com",
        "landline_number": "+913857614343",
        "mobile_number": "+913854559033"
      },
      "messaging_product": "whatsapp"
    }
  ]
}
```


# Add India-Based Business Compliance Info

```ts
async addIndiaBasedBusinessComplianceInfo(
  body: string,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SampleResponse1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `string` | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SampleResponse1`](../../doc/models/sample-response-1.md).

## Example Usage

```ts
const body = '{\n    "messaging_product": "whatsapp",\n    "entity_name": "<ENTITY_NAME>",\n    "entity_type": "<ENTITY_TYPE>",\n    "is_registered": <IS_REGISTERED>,\n    "grievance_officer_details": {\n        "name": "<GRIEVANCE_OFFER_NAME>",\n        "email": "<GRIEVANCE_OFFER_EMAIL>",\n        "landline_number": "<GRIEVANCE_OFFER_LANDLINE_NUMBER>",\n        "mobile_number": "<GRIEVANCE_OFFER_MOBILE_NUMBER>"\n    },\n    "customer_care_details": {\n        "email": "<CUSTOMER_CARE_EMAIL>",\n        "landline_number": "<CUSTOMER_CARE_LANDLINE_NUMBER>",\n        "mobile_number": "<CUSTOMER_CARE_MOBILE_NUMBER>"\n    }\n}';

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await businessComplianceController.addIndiaBasedBusinessComplianceInfo(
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

