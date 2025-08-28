# Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)

```ts
const analyticsController = new AnalyticsController(client);
```

## Class Name

`AnalyticsController`

## Methods

* [Get Analytics](../../doc/controllers/analytics.md#get-analytics)
* [Get Conversation Analytics](../../doc/controllers/analytics.md#get-conversation-analytics)


# Get Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)
- Endpoint reference: [WhatsApp Business Account > Analytics](https://developers.facebook.com/docs/graph-api/reference/waba-analytics/)

```ts
async getAnalytics(
  fields: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleReponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleReponse`](../../doc/models/example-reponse.md).

## Example Usage

```ts
const fields = 'analytics.start(1680503760).end(1680564980).granularity(DAY).phone_numbers([]).country_codes(["US", "BR"])';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await analyticsController.getAnalytics(
    fields,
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

## Example Response *(as JSON)*

```json
{
  "analytics": {
    "phone_numbers": [
      "16505550111",
      "16505550112",
      "16505550113"
    ],
    "country_codes": [
      "US",
      "BR"
    ],
    "granularity": "DAY",
    "data_points": [
      {
        "start": 1543543200,
        "end": 1543629600,
        "sent": 196093,
        "delivered": 179715
      },
      {
        "start": 1543629600,
        "end": 1543716000,
        "sent": 147649,
        "delivered": 139032
      },
      {
        "start": 1543716000,
        "end": 1543802400,
        "sent": 61988,
        "delivered": 58830
      },
      {
        "start": 1543802400,
        "end": 1543888800,
        "sent": 132465,
        "delivered": 124392
      },
      {
        "start": 1543888800,
        "end": 1543975200,
        "sent": 181002,
        "delivered": 167335
      },
      {
        "start": 1543975200,
        "end": 1544061600,
        "sent": 168687,
        "delivered": 157838
      },
      {
        "start": 1544061600,
        "end": 1544148000,
        "sent": 161832,
        "delivered": 152383
      }
    ]
  },
  "id": "952305634918047"
}
```


# Get Conversation Analytics

- Guide: [Analytics](https://developers.facebook.com/docs/whatsapp/business-management-api/analytics)
- Endpoint reference: [WhatsApp Business Account > Analytics](https://developers.facebook.com/docs/graph-api/reference/waba-analytics/)

```ts
async getConversationAnalytics(
  fields: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse30>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse30`](../../doc/models/example-response-30.md).

## Example Usage

```ts
const fields = 'conversation_analytics.start(1656661480).end(1674859480).granularity(MONTHLY).conversation_directions(["business_initiated"]).dimensions(["conversation_type", "conversation_direction"])';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await analyticsController.getConversationAnalytics(
    fields,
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

## Example Response *(as JSON)*

```json
{
  "analytics": {
    "phone_numbers": [
      "16505550111",
      "16505550112",
      "16505550113"
    ],
    "country_codes": [
      "US",
      "BR"
    ],
    "granularity": "DAY",
    "data_points": [
      {
        "start": 1543543200,
        "end": 1543629600,
        "sent": 196093,
        "delivered": 179715
      },
      {
        "start": 1543629600,
        "end": 1543716000,
        "sent": 147649,
        "delivered": 139032
      },
      {
        "start": 1543716000,
        "end": 1543802400,
        "sent": 61988,
        "delivered": 58830
      },
      {
        "start": 1543802400,
        "end": 1543888800,
        "sent": 132465,
        "delivered": 124392
      },
      {
        "start": 1543888800,
        "end": 1543975200,
        "sent": 181002,
        "delivered": 167335
      },
      {
        "start": 1543975200,
        "end": 1544061600,
        "sent": 168687,
        "delivered": 157838
      },
      {
        "start": 1544061600,
        "end": 1544148000,
        "sent": 161832,
        "delivered": 152383
      }
    ]
  },
  "id": "952305634918047"
}
```

