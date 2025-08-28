# Payments API-SG

```ts
const paymentsAPISGController = new PaymentsAPISGController(client);
```

## Class Name

`PaymentsAPISGController`

## Methods

* [Send Order Details Message](../../doc/controllers/payments-api-sg.md#send-order-details-message)
* [Send Order Status Message](../../doc/controllers/payments-api-sg.md#send-order-status-message)


# Send Order Details Message

Guide: [Payments API - SG](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-sg)

```ts
async sendOrderDetailsMessage(
  body: SendOrderDetailsMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendOrderDetailsMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderDetailsMessageRequest`](../../doc/models/send-order-details-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendOrderDetailsMessage`](../../doc/models/send-order-details-message.md).

## Example Usage

```ts
const body: SendOrderDetailsMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-WA-ID}}',
  type: 'interactive',
  interactive: {
    type: 'order_details',
    orderDetails: {
      header: {
        type: 'image',
        image: {
          link: 'http(s)://the-url',
          provider: {
            name: 'provider-name',
          },
        },
      },
      body: {
        text: 'your-text-body-content',
      },
      footer: {
        text: 'your-text-footer-content',
      },
      action: {
        referenceId: 'unique-reference-id',
        type: 'digital-goods',
        paymentType: 'p2m-lite:stripe',
        paymentConfiguration: 'my-payment-config-name',
        currency: 'SGD',
        totalAmount: {
          value: 1000,
          offset: 100,
        },
        order: {
          status: 'pending',
          items: [
            {
              retailerId: '1234567',
              name: 'bread',
              amount: {
                value: 10000,
                offset: 100,
              },
              saleAmount: {
                value: 100,
                offset: 100,
              },
              quantity: 1,
            }
          ],
          subtotal: {
            value: 20000,
            offset: 100,
          },
          tax: {
            value: 1000,
            offset: 100,
            description: 'optional_text',
          },
          shipping: {
            value: 1000,
            offset: 100,
            description: 'optional_text',
          },
          discount: {
            value: 1000,
            offset: 100,
            description: 'optional_text',
            discountProgramName: 'optional_text',
          },
          catalogId: 'optional-catalog_id',
          expiration: {
            timestamp: 'utc_timestamp_in_seconds',
            description: 'cancellation-explanation',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await paymentsAPISGController.sendOrderDetailsMessage(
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
      "input": "+1-631-555-5555",
      "wa_id": "16315555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGFlaCGg0xcvAdgmZ9plHrf2Mh-o"
    }
  ]
}
```


# Send Order Status Message

Guide: [Payments API - SG](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-sg)

```ts
async sendOrderStatusMessage(
  body: SendOrderStatusMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendOrderStatusMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderStatusMessageRequest`](../../doc/models/send-order-status-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendOrderStatusMessage`](../../doc/models/send-order-status-message.md).

## Example Usage

```ts
const body: SendOrderStatusMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-WA-ID}}',
  type: 'interactive',
  interactive: {
    type: 'order_status',
    body: {
      text: 'your-text-body-content',
    },
    action: {
      name: 'review_order',
      parameters: {
        referenceId: 'unique-reference-id-from-order-details-msg',
        order: {
          status: 'processing',
          description: 'optional-text',
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await paymentsAPISGController.sendOrderStatusMessage(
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
      "input": "+1-631-555-5555",
      "wa_id": "16315555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGFlaCGg0xcvAdgmZ9plHrf2Mh-o"
    }
  ]
}
```

