# Billing

- Help Center Article: [About billing for your WhatsApp Business Account](https://www.facebook.com/business/help/2225184664363779)

```ts
const billingController = new BillingController(client);
```

## Class Name

`BillingController`


# Get Credit Lines

- Endpoint reference: [Business > Extendedcredits](https://developers.facebook.com/docs/marketing-api/reference/extended-credit/)

```ts
async getCreditLines(
  businessID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse31>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse31`](../../doc/models/example-response-31.md).

## Example Usage

```ts
const businessID = 'Business-ID4';

try {
  const { result, ...httpResponse } = await billingController.getCreditLines(businessID);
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
      "id": "1972385232742146",
      "legal_entity_name": "Lucky Shrub"
    }
  ]
}
```

