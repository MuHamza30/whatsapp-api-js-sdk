# Business Portfolio

```ts
const businessPortfolioController = new BusinessPortfolioController(client);
```

## Class Name

`BusinessPortfolioController`


# Get Business Portfolio Specific Fields

Endpoint reference: [Business](https://developers.facebook.com/docs/marketing-api/reference/business/)

```ts
async getBusinessPortfolioSpecificFields(
  fields: string,
  businessID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse29>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `businessID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse29`](../../doc/models/example-response-29.md).

## Example Usage

```ts
const fields = 'id,name,timezone_id';

const businessID = 'Business-ID4';

try {
  const { result, ...httpResponse } = await businessPortfolioController.getBusinessPortfolioSpecificFields(
    fields,
    businessID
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
  "id": "506914307656634",
  "name": "Lucky Shrub",
  "timezone_id": 0
}
```

