# Payments API-IN

```ts
const paymentsAPIINController = new PaymentsAPIINController(client);
```

## Class Name

`PaymentsAPIINController`

## Methods

* [Send Order Details Message](../../doc/controllers/payments-api-in.md#send-order-details-message)
* [Send Order Status Message](../../doc/controllers/payments-api-in.md#send-order-status-message)


# Send Order Details Message

**These APIs are in beta. Please reach out to Meta Business Engineering teams with your WABA ID to gain access.**

Guide: [Payments API - IN](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-in)

```ts
async sendOrderDetailsMessage(
  body: SendOrderDetailsMessageRequest1,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendOrderDetailsMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendOrderDetailsMessageRequest1`](../../doc/models/send-order-details-message-request-1.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendOrderDetailsMessage`](../../doc/models/send-order-details-message.md).

## Example Usage

```ts
const body: SendOrderDetailsMessageRequest1 = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-WA-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'order_details',
    header: {
      type: 'image',
      image: {
        link: 'https://upload.wikimedia.org/wikipedia/commons/thumb/3/3b/Home_made_sour_dough_bread.jpg/640px-Home_made_sour_dough_bread.jpg',
      },
    },
    body: {
      text: 'your-text-body-content',
    },
    footer: {
      text: 'your-text-footer-content',
    },
    action: {
      name: 'review_and_pay',
      parameters: {
        referenceId: 'unique-reference-id',
        type: 'digital-goods',
        paymentType: 'upi',
        paymentConfiguration: 'my-payment-config-name',
        currency: 'INR',
        totalAmount: {
          value: 1100,
          offset: 100,
        },
        order: {
          status: 'pending',
          items: [
            {
              retailerId: '1234567',
              name: 'bread',
              amount: {
                value: 1500,
                offset: 100,
              },
              saleAmount: {
                value: 1000,
                offset: 100,
              },
              quantity: 1,
            }
          ],
          subtotal: {
            value: 1000,
            offset: 100,
          },
          tax: {
            value: 100,
            offset: 100,
            description: 'optional_text',
          },
          shipping: {
            value: 100,
            offset: 100,
            description: 'optional_text',
          },
          discount: {
            value: 100,
            offset: 100,
            description: 'optional_text',
            discountProgramName: 'optional_text',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await paymentsAPIINController.sendOrderDetailsMessage(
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

**These APIs are in beta. Please reach out to Meta Business Engineering teams with your WABA ID to gain access.**

Guide: [Payments API - IN](https://developers.facebook.com/docs/whatsapp/cloud-api/payments-api/payments-in)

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
  to: '{{Recipient-WA-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'order_status',
    body: {
      text: 'your-text-body-content',
    },
    action: {
      name: 'review_order',
      parameters: {
        referenceId: 'unique-reference-id',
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
  const { result, ...httpResponse } = await paymentsAPIINController.sendOrderStatusMessage(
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

