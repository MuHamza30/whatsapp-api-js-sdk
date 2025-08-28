# Typingindicators

```ts
const typingindicatorsController = new TypingindicatorsController(client);
```

## Class Name

`TypingindicatorsController`


# Send Typing Indicator and Read Receipt

- Guide: [Typing indicators](https://developers.facebook.com/docs/whatsapp/cloud-api/typing-indicators)

- Endpoint reference: [WhatsApp Business Phone Number &gt; Messages](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/messages/#Creating)

```ts
async sendTypingIndicatorAndReadReceipt(
  body: SendTypingIndicatorAndReadReceiptRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendTypingIndicatorAndReadReceipt>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTypingIndicatorAndReadReceiptRequest`](../../doc/models/send-typing-indicator-and-read-receipt-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendTypingIndicatorAndReadReceipt`](../../doc/models/send-typing-indicator-and-read-receipt.md).

## Example Usage

```ts
const body: SendTypingIndicatorAndReadReceiptRequest = {
  messagingProduct: 'whatsapp',
  status: 'read',
  messageId: '<WHATSAPP_MESSAGE_ID>',
  typingIndicator: {
    type: 'text',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await typingIndicatorsController.sendTypingIndicatorAndReadReceipt(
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

