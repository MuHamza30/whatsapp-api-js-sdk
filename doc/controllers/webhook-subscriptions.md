# Webhook Subscriptions

```ts
const webhookSubscriptionsController = new WebhookSubscriptionsController(client);
```

## Class Name

`WebhookSubscriptionsController`

## Methods

* [Subscribe to a WABA](../../doc/controllers/webhook-subscriptions.md#subscribe-to-a-waba)
* [Get All Subscriptions for a WABA](../../doc/controllers/webhook-subscriptions.md#get-all-subscriptions-for-a-waba)
* [Unsubscribe From a WABA](../../doc/controllers/webhook-subscriptions.md#unsubscribe-from-a-waba)
* [Override Callback URL](../../doc/controllers/webhook-subscriptions.md#override-callback-url)


# Subscribe to a WABA

Subscribe an app to a WhatsApp Business Account. For more information about subscribing to a WhatsApp Business Account, see [Subscribe to a WhatsApp Business Account](https://developers.facebook.com/docs/whatsapp/embedded-signup/webhooks#subscribe-to-a-whatsapp-business-account).

```ts
async subscribeToAWABA(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SubscribeToAWABA>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SubscribeToAWABA`](../../doc/models/subscribe-to-awaba.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await webhookSubscriptionsController.subscribeToAWABA(wABAID);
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


# Get All Subscriptions for a WABA

To get a list of apps subscribed to Webhooks for a WABA, send a **GET** request to the **`subscribed_apps`** endpoint on the WABA:

```ts
async getAllSubscriptionsForAWABA(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetAllSubscriptionsForAWABA>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetAllSubscriptionsForAWABA`](../../doc/models/get-all-subscriptions-for-awaba.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await webhookSubscriptionsController.getAllSubscriptionsForAWABA(wABAID);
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
      "whatsapp_business_api_data": {
        "link": "<APP1_LINK>",
        "name": "<APP1_NAME>",
        "id": "7234002551525653"
      }
    },
    {
      "whatsapp_business_api_data": {
        "link": "<APP2_LINK>",
        "name": "<APP2_LINK>",
        "id": "3736565603394103"
      }
    }
  ]
}
```


# Unsubscribe From a WABA

To unsubscribe your app from webhooks for a WhatsApp Business Account, send a **DELETE** request to the `/subscribed_apps/` endpoint on the WABA.

```ts
async unsubscribeFromAWABA(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UnsubscribeFromAWABA>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UnsubscribeFromAWABA`](../../doc/models/unsubscribe-from-awaba.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await webhookSubscriptionsController.unsubscribeFromAWABA(wABAID);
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


# Override Callback URL

If you want to subscribe to Webhooks for multiple WhatsApp Business Accounts but want messages field Webhooks notifications to be sent to different callback URLs for each WABA, you can override the callback URL when subscribing to Webhooks for each WABA.

To do this, first verify that the alternate Webhook endpoint can receive and process Webhooks notifications. Then, subscribe to Webhooks for the WABA as your normally would, but include the alternate endpoint's callback URL along with its verification token as a JSON payload:

For more information, see [Overriding the Callback URL](https://developers.facebook.com/docs/whatsapp/embedded-signup/webhooks#overriding-the-callback-url).

```ts
async overrideCallbackURL(
  body: OverrideCallbackURLRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<OverrideCallbackURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`OverrideCallbackURLRequest`](../../doc/models/override-callback-url-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`OverrideCallbackURL`](../../doc/models/override-callback-url.md).

## Example Usage

```ts
const body: OverrideCallbackURLRequest = {
  overrideCallbackUri: '<ALTERNATE_WEBHOOK_ENDPOINT_URL>',
  verifyToken: '<ALTERNATE_WEBOOK_ENDPOINT_VERIFICATION_TOKEN>',
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await webhookSubscriptionsController.overrideCallbackURL(
    body,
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
  "data": [
    {
      "override_callback_uri": "https://alternate-endpoint-callback.com/webhook",
      "whatsapp_business_api_data": {
        "id": "670843887433847",
        "link": "https://www.facebook.com/games/?app_id=67084...",
        "name": "Jaspers Market"
      }
    }
  ]
}
```

