# Webhook Payload Reference

```ts
const webhookPayloadReferenceController = new WebhookPayloadReferenceController(client);
```

## Class Name

`WebhookPayloadReferenceController`

## Methods

* [Received Text Message](../../doc/controllers/webhook-payload-reference.md#received-text-message)
* [Received Text Message With Show Security Notifications](../../doc/controllers/webhook-payload-reference.md#received-text-message-with-show-security-notifications)
* [Received Message With Reaction](../../doc/controllers/webhook-payload-reference.md#received-message-with-reaction)
* [Received Media Message With Image](../../doc/controllers/webhook-payload-reference.md#received-media-message-with-image)
* [Received Media Message With Sticker](../../doc/controllers/webhook-payload-reference.md#received-media-message-with-sticker)
* [Received Contact Messages](../../doc/controllers/webhook-payload-reference.md#received-contact-messages)
* [Received Static Location Messages](../../doc/controllers/webhook-payload-reference.md#received-static-location-messages)
* [Received Message Triggered by Click to Whats App Ads](../../doc/controllers/webhook-payload-reference.md#received-message-triggered-by-click-to-whats-app-ads)
* [Received Unknown Messages](../../doc/controllers/webhook-payload-reference.md#received-unknown-messages)
* [Message Status Update Notifications](../../doc/controllers/webhook-payload-reference.md#message-status-update-notifications)
* [Received Callback From a Quick Reply Button Click](../../doc/controllers/webhook-payload-reference.md#received-callback-from-a-quick-reply-button-click)
* [Status Message Sent - User Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-sent---user-initiated)
* [Status Message Sent - Business-Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-sent---business-initiated)
* [Status Message Sent - Business Reply to User](../../doc/controllers/webhook-payload-reference.md#status-message-sent---business-reply-to-user)
* [Status Message Delivered - User Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---user-initiated)
* [Status Message Delivered - Business From User-Initiated](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---business-from-user-initiated)
* [Status Message Delivered - Business Delivered From User](../../doc/controllers/webhook-payload-reference.md#status-message-delivered---business-delivered-from-user)
* [Status Message Deleted](../../doc/controllers/webhook-payload-reference.md#status-message-deleted)
* [Status Message Failed](../../doc/controllers/webhook-payload-reference.md#status-message-failed)
* [Received Product Enquiry Message](../../doc/controllers/webhook-payload-reference.md#received-product-enquiry-message)
* [Received Order Messages](../../doc/controllers/webhook-payload-reference.md#received-order-messages)
* [Status Transaction Status - Order Details Message](../../doc/controllers/webhook-payload-reference.md#status-transaction-status---order-details-message)


# Received Text Message

The following is an example of a text message you received from a customer:

```ts
async receivedTextMessage(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedTextMessage();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Text Message With Show Security Notifications

The following is an example of a text message you receive from a customer, when you have the **`show_security_notifications`** parameter set to **`true`** in the **application settings**.

```ts
async receivedTextMessageWithShowSecurityNotifications(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedTextMessageWithShowSecurityNotifications();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Message With Reaction

If the message being reacted to is more than 30 days old the reaction message webhook will not be delivered. Note that for reactions, the **`timestamp`** value indicates when the customer sent the reaction, not when the Webhook was generated.

```ts
async receivedMessageWithReaction(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedMessageWithReaction();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Media Message With Image

When a message with media is received, the WhatsApp Business API downloads the media. A notification is sent to your Webhook once the media is downloaded.

The Webhook notification contains information that identifies the media object and enables you to find and retrieve the object. [Use the media endpoints to retrieve the media](#39a02bc0-ede1-4848-b24e-4ac3d501aaea).

```ts
async receivedMediaMessageWithImage(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedMediaMessageWithImage();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Media Message With Sticker

When you receive a media message containing a sticker, WhatsApp Business API downloads the sticker and a notification is sent to your Webhook once the sticker is downloaded.

The Webhook notification contains information that identifies the media object and allows you to find and retrieve the object. [Use the media endpoints to retrieve the media](https://desktop.postman.com/?desktopVersion=9.16.0&userId=14291747&teamId=1367031).

```ts
async receivedMediaMessageWithSticker(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedMediaMessageWithSticker();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Contact Messages

The following is an example of a contact message you received from a customer:

```ts
async receivedContactMessages(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedContactMessages();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Static Location Messages

The following is an example of a static location message you received from a customer.

```ts
async receivedStaticLocationMessages(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedStaticLocationMessages();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Message Triggered by Click to Whats App Ads

```ts
async receivedMessageTriggeredByClickToWhatsAppAds(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedMessageTriggeredByClickToWhatsAppAds();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Unknown Messages

It’s possible to receive an unknown message callback notification. The following is an example of a message you received from a customer that is not supported.

```ts
async receivedUnknownMessages(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedUnknownMessages();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Message Status Update Notifications

The WhatsApp Business API sends notifications to inform you of the status of the messages between you and users. When a message is sent successfully, you receive a notification when the message is sent, delivered, and read. The order of these notifications in your app may not reflect the actual timing of the message status. You can view the timestamp to determine the timing.

The following is an example of successful message status update Webhooks:

```ts
async messageStatusUpdateNotifications(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.messageStatusUpdateNotifications();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Callback From a Quick Reply Button Click

When your customer clicks on a quick reply button in an [interactive message template](#eed16be1-5e49-4a48-8710-398820b4b5dd), a response is sent. Below is an example of the callback format.

```ts
async receivedCallbackFromAQuickReplyButtonClick(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedCallbackFromAQuickReplyButtonClick();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Sent - User Initiated

The following notification is received when a business sends a message as part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a free entry point):

```ts
async statusMessageSentUserInitiated(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageSentUserInitiated();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Sent - Business-Initiated

The following notification is received when a business sends a message as part of a [business-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works):

```ts
async statusMessageSentBusinessInitiated(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageSentBusinessInitiated();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Sent - Business Reply to User

```ts
async statusMessageSentBusinessReplyToUser(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageSentBusinessReplyToUser();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Delivered - User Initiated

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points)):

```ts
async statusMessageDeliveredUserInitiated(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageDeliveredUserInitiated();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Delivered - Business From User-Initiated

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) (if that conversation did not originate in a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points)):

```ts
async statusMessageDeliveredBusinessFromUserInitiated(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageDeliveredBusinessFromUserInitiated();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Delivered - Business Delivered From User

The following notification is received when a business’ message is delivered and that message is part of a [user-initiated conversation](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#how-it-works) originating from a [free entry point](https://developers.facebook.com/docs/whatsapp/pricing/conversationpricing#free-entry-points):

```ts
async statusMessageDeliveredBusinessDeliveredFromUser(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageDeliveredBusinessDeliveredFromUser();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Deleted

Currently, the Cloud API does not support webhook status updates for deleted messages. If a user deletes a message, you will receive a webhook with an error code for an unsupported message type:

```ts
async statusMessageDeleted(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageDeleted();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Message Failed

The following notification shows a Webhook with failed status:

```ts
async statusMessageFailed(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusMessageFailed();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Product Enquiry Message

A Product Enquiry Message is received when a user is asking for more information about a specific product. These can be received as in two scenarios:<ol><li>When a customer replies to Single or Multi-Product Messages</li><li>When a customer accesses a business’ catalog through another entry point, navigates to a **Product Details Page**, and clicks **Message Business about this Product**.</li></ol>

```ts
async receivedProductEnquiryMessage(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedProductEnquiryMessage();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Received Order Messages

```ts
async receivedOrderMessages(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.receivedOrderMessages();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Status Transaction Status - Order Details Message

The following notification is received when a business sends a message which opens a service [conversation](https://developers.facebook.com/docs/whatsapp/pricing#conversations):

```ts
async statusTransactionStatusOrderDetailsMessage(
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await webhookPayloadReferenceController.statusTransactionStatusOrderDetailsMessage();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

