# Whats App Business Accounts WAB As

```ts
const whatsAppBusinessAccountsWABAsController = new WhatsAppBusinessAccountsWABAsController(client);
```

## Class Name

`WhatsAppBusinessAccountsWABAsController`

## Methods

* [Get WABA](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-waba)
* [Get Owned WAB As](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-owned-wab-as)
* [Get Shared WAB As](../../doc/controllers/whats-app-business-accounts-wab-as.md#get-shared-wab-as)


# Get WABA

- Endpoint reference: [WhatsApp Business Account](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account)

```ts
async getWABA(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse`](../../doc/models/example-response.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await whatsAppBusinessAccountsWABAsController.getWABA(wABAID);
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
  "id": "104996122399160",
  "name": "Lucky Shrub",
  "timezone_id": "1",
  "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea"
}
```


# Get Owned WAB As

Endpoint reference: [Business > Extended Credits](https://developers.facebook.com/docs/marketing-api/reference/business/extendedcredits/)

```ts
async getOwnedWABAs(
  businessID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse1>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse1`](../../doc/models/example-response-1.md).

## Example Usage

```ts
const businessID = 'Business-ID4';

try {
  const { result, ...httpResponse } = await whatsAppBusinessAccountsWABAsController.getOwnedWABAs(businessID);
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
      "id": "104996122399160",
      "name": "Lucky Shrub",
      "timezone_id": "1",
      "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea"
    },
    {
      "id": "102290129340398",
      "name": "Test WhatsApp Business Account",
      "timezone_id": "1",
      "message_template_namespace": "ba30dd89_2ebd_41e4_b805_f2c05ae04cc9"
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIUnpPVXRnY3BPN19rTVItOG51T291YURjV3BaeXRXU29adDVreS04ekhSNl9YWTlfdmN3SHlyTEk1a2FRdnlWanBqM1FuQm1uZAHhfYl9UMTNCYjM3MWV3",
      "after": "QVFIUjBrRUs5QVJuUDhDSmZARMlc2dXRYNXBmMjMtRUt3SmFlbk9PRk43azdiN1VQaW1HcnRkejFzZATNoNDdTdGVWMDhjamVvY25HWnI4WjIzX0hYSk40NHhB"
    }
  }
}
```


# Get Shared WAB As

```ts
async getSharedWABAs(
  businessID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetListOfSharedWABAs>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `businessID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetListOfSharedWABAs`](../../doc/models/get-list-of-shared-wab-as.md).

## Example Usage

```ts
const businessID = 'Business-ID4';

try {
  const { result, ...httpResponse } = await whatsAppBusinessAccountsWABAsController.getSharedWABAs(businessID);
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
      "id": 1906385232743451,
      "name": "My WhatsApp Business Account",
      "currency": "USD",
      "timezone_id": "1",
      "message_template_namespace": "abcdefghijk_12lmnop"
    },
    {
      "id": 1972385232742141,
      "name": "My Regional Account",
      "currency": "INR",
      "timezone_id": "5",
      "message_template_namespace": "12abcdefghijk_34lmnop"
    }
  ],
  "paging": {
    "cursors": {
      "before": "abcdefghij",
      "after": "klmnopqr"
    }
  }
}
```

