# Messages

<!-- 
You can use this API to send text messages, media, and message templates to your customers. To send a message, create a **Message** object. Each message is identified by a unique ID. You can also mark an incoming message as read through the `/messages` endpoint. You can track message status with Webhooks by ID. 
-->
Use the **`/{{Phone-Number-ID}}/messages`** endpoint to send text messages, media (audio, documents, images, and video), and message templates to your customers. For more information relating to the messages you can send, see [Messages](#1f4f7644-cc97-40b5-b8e4-c19da268fff1).

Messages are identified by a unique ID. You can track message status in the Webhooks through its ID. You could also mark an incoming message as read through the **`/{{Phone-Number-ID}}/messages`** endpoint.

## Prerequisites

* [User Access Token](https://developers.facebook.com/docs/facebook-login/access-tokens#usertokens) with **`whatsapp_business_messaging`** permission
* `phone-number-id` for your registered WhatsApp account. See [Get Phone Number](#c72d9c17-554d-4ae1-8f9e-b28a94010b28).

```ts
const messagesController = new MessagesController(client);
```

## Class Name

`MessagesController`

## Methods

* [Send Text Message](../../doc/controllers/messages.md#send-text-message)
* [Send Reply to Text Message](../../doc/controllers/messages.md#send-reply-to-text-message)
* [Send Text Message With Preview URL](../../doc/controllers/messages.md#send-text-message-with-preview-url)
* [Send Reply With Reaction Message](../../doc/controllers/messages.md#send-reply-with-reaction-message)
* [Send Image Message by ID](../../doc/controllers/messages.md#send-image-message-by-id)
* [Send Reply to Image Message by ID](../../doc/controllers/messages.md#send-reply-to-image-message-by-id)
* [Send Image Message by URL](../../doc/controllers/messages.md#send-image-message-by-url)
* [Send Reply to Image Message by URL](../../doc/controllers/messages.md#send-reply-to-image-message-by-url)
* [Send Audio Message by ID](../../doc/controllers/messages.md#send-audio-message-by-id)
* [Send Reply to Audio Message by ID](../../doc/controllers/messages.md#send-reply-to-audio-message-by-id)
* [Send Audio Message by URL](../../doc/controllers/messages.md#send-audio-message-by-url)
* [Send Reply to Audio Message by URL](../../doc/controllers/messages.md#send-reply-to-audio-message-by-url)
* [Send Document Message by ID](../../doc/controllers/messages.md#send-document-message-by-id)
* [Send Reply to Document Message by ID](../../doc/controllers/messages.md#send-reply-to-document-message-by-id)
* [Send Document Message by URL](../../doc/controllers/messages.md#send-document-message-by-url)
* [Send Reply to Document Message by URL](../../doc/controllers/messages.md#send-reply-to-document-message-by-url)
* [Send Sticker Message by ID](../../doc/controllers/messages.md#send-sticker-message-by-id)
* [Send Reply to Sticker Message by ID](../../doc/controllers/messages.md#send-reply-to-sticker-message-by-id)
* [Send Sticker Message by URL](../../doc/controllers/messages.md#send-sticker-message-by-url)
* [Send Reply to Sticker Message by URL](../../doc/controllers/messages.md#send-reply-to-sticker-message-by-url)
* [Send Video Message by ID](../../doc/controllers/messages.md#send-video-message-by-id)
* [Send Reply to Video Message by ID](../../doc/controllers/messages.md#send-reply-to-video-message-by-id)
* [Send Video Message by URL](../../doc/controllers/messages.md#send-video-message-by-url)
* [Send Reply to Video Message by URL](../../doc/controllers/messages.md#send-reply-to-video-message-by-url)
* [Send Contact Message](../../doc/controllers/messages.md#send-contact-message)
* [Send Reply to Contact Message](../../doc/controllers/messages.md#send-reply-to-contact-message)
* [Send Location Message](../../doc/controllers/messages.md#send-location-message)
* [Send Reply to Location Message](../../doc/controllers/messages.md#send-reply-to-location-message)
* [Send Message Template Text](../../doc/controllers/messages.md#send-message-template-text)
* [Send Message Template Media](../../doc/controllers/messages.md#send-message-template-media)
* [Send Message Template Interactive](../../doc/controllers/messages.md#send-message-template-interactive)
* [Send List Message](../../doc/controllers/messages.md#send-list-message)
* [Send Reply to List Message](../../doc/controllers/messages.md#send-reply-to-list-message)
* [Send Reply Button](../../doc/controllers/messages.md#send-reply-button)
* [Mark Message as Read](../../doc/controllers/messages.md#mark-message-as-read)
* [Send Single Product Message](../../doc/controllers/messages.md#send-single-product-message)
* [Send Multi-Product Message](../../doc/controllers/messages.md#send-multi-product-message)
* [Send Catalog Message](../../doc/controllers/messages.md#send-catalog-message)
* [Send Catalog Template Message](../../doc/controllers/messages.md#send-catalog-template-message)


# Send Text Message

To send a text message, make a **POST** call to **`/{{{Phone-Number-ID}}/messages`** and attach a message object with `type = "text"`. Then, add a `text object`.

For more information about the `Text Object` structure, see [Text object](#fa59d67b-dc6f-446a-a0fd-f97537afbd2e).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendTextMessage(
  body: SendTextMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendTextMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTextMessageRequest`](../../doc/models/send-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendTextMessage`](../../doc/models/send-text-message.md).

## Example Usage

```ts
const body: SendTextMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'text',
  text: {
    previewUrl: false,
    body: 'text-message-content',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendTextMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Text Message

To send a reply-to text message, make a **POST** call to **`/{{{Phone-Number-ID}}/messages`** and use the **`context.message_id`** field.

Context field is used for specifying to which previous message (**`context.message_id`**) you are replying to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |

For more information about the `Text Object` structure, see [Text object](#fa59d67b-dc6f-446a-a0fd-f97537afbd2e).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToTextMessage(
  body: SendReplyToTextMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToTextMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToTextMessageRequest`](../../doc/models/send-reply-to-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToTextMessage`](../../doc/models/send-reply-to-text-message.md).

## Example Usage

```ts
const body: SendReplyToTextMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'text',
  text: {
    previewUrl: false,
    body: '<TEXT_MSG_CONTENT>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToTextMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Text Message With Preview URL

```ts
async sendTextMessageWithPreviewURL(
  body: SendTextMessageWithPreviewURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendTextMessageWithPreviewURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendTextMessageWithPreviewURLRequest`](../../doc/models/send-text-message-with-preview-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendTextMessageWithPreviewURL`](../../doc/models/send-text-message-with-preview-url.md).

## Example Usage

```ts
const body: SendTextMessageWithPreviewURLRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  text: {
    previewUrl: true,
    body: 'Please visit https://youtu.be/hpltvTEiRrY to inspire your day!',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendTextMessageWithPreviewURL(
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply With Reaction Message

To send reaction messages, make a **POST** call to `/PHONE_NUMBER_ID/messages` and attach a message object with `type = reaction`. Then, add a **`reaction`** object.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send a reply with a reaction, set this string value to `"reaction"`. |
| **`reaction`** | **Required**. <br/> The [reaction object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#reaction-object) you are using for your reply. |

If the previous message is more than 30 days old or doesn't correspond to any message in the conversation, the reaction message will not be delivered and you will receive a Webhook with the code `131009`.

```ts
async sendReplyWithReactionMessage(
  body: SendReplyWithReactionMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyWithReactionMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyWithReactionMessageRequest`](../../doc/models/send-reply-with-reaction-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyWithReactionMessage`](../../doc/models/send-reply-with-reaction-message.md).

## Example Usage

```ts
const body: SendReplyWithReactionMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'reaction',
  reaction: {
    messageId: '<WAM_ID>',
    emoji: '<EMOJI>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyWithReactionMessage(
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
      "input": "<PHONE_NUMBER>",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLM..."
    }
  ]
}
```


# Send Image Message by ID

To send a reply to an image message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Then add a corresponding `image object`.

Send an image message to your customers using link or media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendImageMessageByID(
  body: SendImageMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendImageMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendImageMessageByIDRequest`](../../doc/models/send-image-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendImageMessageByID`](../../doc/models/send-image-message-by-id.md).

## Example Usage

```ts
const body: SendImageMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'image',
  image: {
    id: '<IMAGE_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendImageMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Image Message by ID

To send a reply-to image message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Add the `image.id` of the image.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "image".|
| **`image.id`** | Specifies the ID of the image you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToImageMessageByID(
  body: SendReplyToImageMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToImageMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToImageMessageByIDRequest`](../../doc/models/send-reply-to-image-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToImageMessageByID`](../../doc/models/send-reply-to-image-message-by-id.md).

## Example Usage

```ts
const body: SendReplyToImageMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'image',
  image: {
    id: '<IMAGE_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToImageMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Image Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `image`. Then, be sure to include the link to the image.

Send an audio message to your customers using a link to an image file.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

```ts
async sendImageMessageByURL(
  body: SendImageMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendImageMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendImageMessageByURLRequest`](../../doc/models/send-image-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendImageMessageByURL`](../../doc/models/send-image-message-by-url.md).

## Example Usage

```ts
const body: SendImageMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'image',
  image: {
    link: 'http(s)://image-url',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendImageMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Image Message by URL

To send an image link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `image`. Then, be sure to include the link to the image.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "image".|
| **`image.link`** | Specifies the link of the image you are using for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToImageMessageByURL(
  body: SendReplyToImageMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToImageMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToImageMessageByURLRequest`](../../doc/models/send-reply-to-image-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToImageMessageByURL`](../../doc/models/send-reply-to-image-message-by-url.md).

## Example Usage

```ts
const body: SendReplyToImageMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'image',
  image: {
    link: 'http(s)://image-url',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToImageMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Audio Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `audio`. Then, add the corresponding `audio object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send an audio message to your customers using the media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendAudioMessageByID(
  body: SendAudioMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendAudioMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendAudioMessageByIDRequest`](../../doc/models/send-audio-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendAudioMessageByID`](../../doc/models/send-audio-message-by-id.md).

## Example Usage

```ts
const body: SendAudioMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'audio',
  audio: {
    id: '<AUDIO_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendAudioMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Audio Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `audio`. Then, add the corresponding `audio object` ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "audio".|
| **`audio.id`** | Specifies the ID of the media object you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToAudioMessageByID(
  body: SendReplyToAudioMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToAudioMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToAudioMessageByIDRequest`](../../doc/models/send-reply-to-audio-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToAudioMessageByID`](../../doc/models/send-reply-to-audio-message-by-id.md).

## Example Usage

```ts
const body: SendReplyToAudioMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'audio',
  audio: {
    id: '<AUDIO_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToAudioMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Audio Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `audio`. Be sure to include the link to the audio.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send an audio message to your customers using link from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendAudioMessageByURL(
  body: SendAudioMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendAudioMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendAudioMessageByURLRequest`](../../doc/models/send-audio-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendAudioMessageByURL`](../../doc/models/send-audio-message-by-url.md).

## Example Usage

```ts
const body: SendAudioMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'audio',
  audio: {
    link: 'http(s)://audio-url',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendAudioMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Audio Message by URL

To send an audio link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `image`. Then, be sure to include the link to the audio.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "audio".|
| **`audio.link`** | Specifies the link of the image you are using for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToAudioMessageByURL(
  body: SendReplyToAudioMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToAudioMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToAudioMessageByURLRequest`](../../doc/models/send-reply-to-audio-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToAudioMessageByURL`](../../doc/models/send-reply-to-audio-message-by-url.md).

## Example Usage

```ts
const body: SendReplyToAudioMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'audio',
  audio: {
    link: 'http(s)://audio-url',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToAudioMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Document Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `document`. Then, add the corresponding `document object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendDocumentMessageByID(
  body: SendDocumentMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendDocumentMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDocumentMessageByIDRequest`](../../doc/models/send-document-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendDocumentMessageByID`](../../doc/models/send-document-message-by-id.md).

## Example Usage

```ts
const body: SendDocumentMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'document',
  document: {
    id: '<DOCUMENT_OBJECT_ID>',
    caption: '<DOCUMENT_CAPTION_TO_SEND>',
    filename: '<DOCUMENT_FILENAME>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendDocumentMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Document Message by ID

To send a reply to document message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `document`. Then, add the corresponding `document object` ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message being replied to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "document".|
| **`document.id`** | Specifies the ID of the document object you are replying to. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToDocumentMessageByID(
  body: SendReplyToDocumentMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToDocumentMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToDocumentMessageByIDRequest`](../../doc/models/send-reply-to-document-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToDocumentMessageByID`](../../doc/models/send-reply-to-document-message-by-id.md).

## Example Usage

```ts
const body: SendReplyToDocumentMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'document',
  document: {
    id: '<DOCUMENT_OBJECT_ID>',
    caption: '<DOCUMENT_CAPTION_TO_SEND>',
    filename: '<DOCUMENT_FILENAME>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToDocumentMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Document Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `document`. Then, include the link to the document.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a document message to your customers using link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendDocumentMessageByURL(
  body: SendDocumentMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendDocumentMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDocumentMessageByURLRequest`](../../doc/models/send-document-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendDocumentMessageByURL`](../../doc/models/send-document-message-by-url.md).

## Example Usage

```ts
const body: SendDocumentMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'document',
  document: {
    link: '<http(s)://document-url>',
    caption: '<DOCUMENT_CAPTION_TEXT>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendDocumentMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Document Message by URL

To send a document link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `document`. Then, be sure to include the link to the document.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "document".|
| **`document.link`** | Specifies the link of the document you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToDocumentMessageByURL(
  body: SendReplyToDocumentMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToDocumentMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToDocumentMessageByURLRequest`](../../doc/models/send-reply-to-document-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToDocumentMessageByURL`](../../doc/models/send-reply-to-document-message-by-url.md).

## Example Usage

```ts
const body: SendReplyToDocumentMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'document',
  document: {
    link: '<http(s)://document-url>',
    caption: '<DOCUMENT_CAPTION_TEXT>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToDocumentMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Sticker Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `sticker`. Then, add the corresponding **`sticker`** object ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a sticker message to your customers using the media ID uploaded from media endpoint.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Always use `"whatsapp"`.
| **`type`** | **Required**<br/> Specifies the media type. Use `"sticker"`.|
| **`sticker.id`** | Specifies the ID of the sticker object you are sending. |

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendStickerMessageByID(
  body: SendStickerMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendStickerMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendStickerMessageByIDRequest`](../../doc/models/send-sticker-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendStickerMessageByID`](../../doc/models/send-sticker-message-by-id.md).

## Example Usage

```ts
const body: SendStickerMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'sticker',
  sticker: {
    id: '<MEDIA_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendStickerMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Sticker Message by ID

To send a reply to sticker message, make a **POST** call to **/{{Phone-Number-ID}}/messages** and attach a media object with type = sticker. Then, add the corresponding sticker object ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use `"sticker"`.|
| **`sticker.id`** | Specifies the ID of the sticker object you are sending. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToStickerMessageByID(
  body: SendReplyToStickerMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToStickerMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToStickerMessageByIDRequest`](../../doc/models/send-reply-to-sticker-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToStickerMessageByID`](../../doc/models/send-reply-to-sticker-message-by-id.md).

## Example Usage

```ts
const body: SendReplyToStickerMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'sticker',
  sticker: {
    id: '<MEDIA_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToStickerMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Sticker Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `sticker`. Then, add a link to the corresponding `sticker` file.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a sticker message to your customers using link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendStickerMessageByURL(
  body: SendStickerMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendStickerMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendStickerMessageByURLRequest`](../../doc/models/send-sticker-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendStickerMessageByURL`](../../doc/models/send-sticker-message-by-url.md).

## Example Usage

```ts
const body: SendStickerMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'sticker',
  sticker: {
    link: '<http(s)://sticker-url>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendStickerMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Sticker Message by URL

To send a sticker link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `sticker`. Then, be sure to include the link to the sticker.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "sticker".|
| **`sticker.link`** | Specifies the link of the sticker you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToStickerMessageByURL(
  body: SendReplyToStickerMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToStickerMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToStickerMessageByURLRequest`](../../doc/models/send-reply-to-sticker-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToStickerMessageByURL`](../../doc/models/send-reply-to-sticker-message-by-url.md).

## Example Usage

```ts
const body: SendReplyToStickerMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'sticker',
  sticker: {
    link: '<http(s)://sticker-url>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToStickerMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Video Message by ID

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `video`. Then, add a corresponding `video object` ID.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a video message to your customers using the media ID uploaded from media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendVideoMessageByID(
  body: SendVideoMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendVideoMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendVideoMessageByIDRequest`](../../doc/models/send-video-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendVideoMessageByID`](../../doc/models/send-video-message-by-id.md).

## Example Usage

```ts
const body: SendVideoMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'video',
  video: {
    caption: '<VIDEO_CAPTION_TEXT>',
    id: '<VIDEO_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendVideoMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Video Message by ID

To send a reply to video message, make a **POST** call to **/{{Phone-Number-ID}}/messages** and attach a media object with type = "video". Then, add the corresponding video object ID.

Assign **`context.message_id`** the message id of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "video".|
| **`video.id`** | Specifies the ID of the video object you are sending. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Sends a video message as a reply to using the media ID uploaded from the /media endpoint.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToVideoMessageByID(
  body: SendReplyToVideoMessageByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToVideoMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToVideoMessageByIDRequest`](../../doc/models/send-reply-to-video-message-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToVideoMessageByID`](../../doc/models/send-reply-to-video-message-by-id.md).

## Example Usage

```ts
const body: SendReplyToVideoMessageByIDRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'video',
  video: {
    caption: '<VIDEO_CAPTION_TEXT>',
    id: '<VIDEO_OBJECT_ID>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToVideoMessageByID(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Video Message by URL

To send a media message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `video`. Then, add a link to the video.

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

Send a video message to your customers using a link.

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendVideoMessageByURL(
  body: SendVideoMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendVideoMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendVideoMessageByURLRequest`](../../doc/models/send-video-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendVideoMessageByURL`](../../doc/models/send-video-message-by-url.md).

## Example Usage

```ts
const body: SendVideoMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'video',
  video: {
    link: '<http(s)://video-url>',
    caption: '<VIDEO_CAPTION_TEXT>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendVideoMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Video Message by URL

To send a video link as a reply to message, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a media object with type = `video`. Then, be sure to include the link to the video.

Assign **`context.message_id`** the message ID of the message you want to reply to.

## Request Parameters

| Parameter | Description |
|---|---|
| **`messaging_product`** | **Required**<br/>Messaging service used for the request. Use `"whatsapp"`.
| **`context.message_id`** | **Required for context object**<br/>Specifies the ID of the message you are replying to. |
| **`type`** | **Required**<br/> Specifies the media type. Use "video".|
| **`video.link`** | Specifies the link to the video you are sending for your reply. |

For more information about the `Media Object` structure, see [Media Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#media-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**. Use the ID listed after **`wamid`** to track your message status.

```ts
async sendReplyToVideoMessageByURL(
  body: SendReplyToVideoMessageByURLRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToVideoMessageByURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToVideoMessageByURLRequest`](../../doc/models/send-reply-to-video-message-by-url-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToVideoMessageByURL`](../../doc/models/send-reply-to-video-message-by-url.md).

## Example Usage

```ts
const body: SendReplyToVideoMessageByURLRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_MSG_YOU_ARE_REPLYING_TO>',
  },
  type: 'video',
  video: {
    link: '<http(s)://video-url>',
    caption: '<VIDEO_CAPTION_TEXT>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToVideoMessageByURL(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Contact Message

To send contact messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type: **`contact`**. Then, add a [contacts object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#contacts-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendContactMessage(
  body: SendContactMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendContactMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendContactMessageRequest`](../../doc/models/send-contact-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendContactMessage`](../../doc/models/send-contact-message.md).

## Example Usage

```ts
const body: SendContactMessageRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  type: 'contacts',
  contacts: [
    {
      addresses: [
        {
          street: '<ADDRESS_STREET>',
          city: '<ADDRESS_CITY>',
          state: '<ADDRESS_STATE>',
          zip: '<ADDRESS_ZIP>',
          country: '<ADDRESS_COUNTRY>',
          countryCode: '<ADDRESS_COUNTRY_CODE>',
          type: '<HOME|WORK>',
        }
      ],
      birthday: '<CONTACT_BIRTHDAY>',
      emails: [
        {
          email: '<CONTACT_EMAIL>',
          type: '<WORK|HOME>',
        }
      ],
      name: {
        formattedName: '<CONTACT_FORMATTED_NAME>',
        firstName: '<CONTACT_FIRST_NAME>',
        lastName: '<CONTACT_LAST_NAME>',
        middleName: '<CONTACT_MIDDLE_NAME>',
        suffix: '<CONTACT_SUFFIX>',
        prefix: '<CONTACT_PREFIX>',
      },
      org: {
        company: '<CONTACT_ORG_COMPANY>',
        department: '<CONTACT_ORG_DEPARTMENT>',
        title: '<CONTACT_ORG_TITLE>',
      },
      phones: [
        {
          phone: '<CONTACT_PHONE>',
          waId: '<CONTACT_WA_ID>',
          type: '<HOME|WORK>',
        }
      ],
      urls: [
        {
          url: '<CONTACT_URL>',
          type: '<HOME|WORK>',
        }
      ],
    }
  ],
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendContactMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Contact Message

To send contact messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type: **`contact`**. Then, add a [contacts object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#contacts-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendReplyToContactMessage(
  body: SendReplyToContactMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToContactMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToContactMessageRequest`](../../doc/models/send-reply-to-contact-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToContactMessage`](../../doc/models/send-reply-to-contact-message.md).

## Example Usage

```ts
const body: SendReplyToContactMessageRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'contacts',
  contacts: [
    {
      addresses: [
        {
          street: '<ADDRESS_STREET>',
          city: '<ADDRESS_CITY>',
          state: '<ADDRESS_STATE>',
          zip: '<ADDRESS_ZIP>',
          country: '<ADDRESS_COUNTRY>',
          countryCode: '<ADDRESS_COUNTRY_CODE>',
          type: '<HOME|WORK>',
        }
      ],
      birthday: '<CONTACT_BIRTHDAY>',
      emails: [
        {
          email: '<CONTACT_EMAIL>',
          type: '<WORK|HOME>',
        }
      ],
      name: {
        formattedName: '<CONTACT_FORMATTED_NAME>',
        firstName: '<CONTACT_FIRST_NAME>',
        lastName: '<CONTACT_LAST_NAME>',
        middleName: '<CONTACT_MIDDLE_NAME>',
        suffix: '<CONTACT_SUFFIX>',
        prefix: '<CONTACT_PREFIX>',
      },
      org: {
        company: '<CONTACT_ORG_COMPANY>',
        department: '<CONTACT_ORG_DEPARTMENT>',
        title: '<CONTACT_ORG_TITLE>',
      },
      phones: [
        {
          phone: '<CONTACT_PHONE>',
          waId: '<CONTACT_WA_ID>',
          type: '<HOME|WORK>',
        }
      ],
      urls: [
        {
          url: '<CONTACT_URL>',
          type: '<HOME|WORK>',
        }
      ],
    }
  ],
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToContactMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Location Message

To send location messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `location`. Then, add a location object.

For more information on the structure of `Location Object`, see [Location Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#location-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendLocationMessage(
  body: SendLocationMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendLocationMessages>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendLocationMessageRequest`](../../doc/models/send-location-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendLocationMessages`](../../doc/models/send-location-messages.md).

## Example Usage

```ts
const body: SendLocationMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'location',
  location: {
    latitude: '<LOCATION_LATITUDE>',
    longitude: '<LOCATION_LONGITUDE>',
    name: '<LOCATION_NAME>',
    address: '<LOCATION_ADDRESS>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendLocationMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Reply to Location Message

To send location messages, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `location`. Then, add a location object.

For more information on the structure of `Location Object`, see [Location Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#location-object).

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendReplyToLocationMessage(
  body: SendReplyToLocationMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToLocationMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToLocationMessageRequest`](../../doc/models/send-reply-to-location-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToLocationMessage`](../../doc/models/send-reply-to-location-message.md).

## Example Usage

```ts
const body: SendReplyToLocationMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'location',
  location: {
    latitude: '<LOCATION_LATITUDE>',
    longitude: '<LOCATION_LONGITUDE>',
    name: '<LOCATION_NAME>',
    address: '<LOCATION_ADDRESS>',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToLocationMessage(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Text

You need to create a message template before you can send one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation#step-1--create-template-using-the-whatsapp-manager) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a text-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendMessageTemplateText(
  body: SendMessageTemplateTextRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendMessageTemplateText>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateTextRequest`](../../doc/models/send-message-template-text-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendMessageTemplateText`](../../doc/models/send-message-template-text.md).

## Example Usage

```ts
const body: SendMessageTemplateTextRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'template-name',
    language: {
      code: 'language-and-locale-code',
    },
    components: [
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: 'text-string',
          },
          {
            type: 'currency',
            currency: {
              fallbackValue: '$100.99',
              code: 'USD',
              amount1000: 100990,
            },
          },
          {
            type: 'date_time',
            dateTime: {
              fallbackValue: 'February 25, 1977',
              dayOfWeek: 5,
              year: 1977,
              month: 2,
              dayOfMonth: 25,
              hour: 15,
              minute: 33,
              calendar: 'GREGORIAN',
            },
          }
        ],
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendMessageTemplateText(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Media

Media message templates allow you to send media content as a header component beyond text template with parameters in the body component. Before sending a message template, you need to create one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a media-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Media-Based message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendMessageTemplateMedia(
  body: SendMessageTemplateMediaRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendMessageTemplateMedia>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateMediaRequest`](../../doc/models/send-message-template-media-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendMessageTemplateMedia`](../../doc/models/send-message-template-media.md).

## Example Usage

```ts
const body: SendMessageTemplateMediaRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'template-name',
    language: {
      code: 'language-and-locale-code',
    },
    components: [
      {
        type: 'header',
        parameters: [
          {
            type: 'image',
            image: {
              link: 'http(s)://the-image-url',
            },
          }
        ],
      },
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: 'text-string',
          },
          {
            type: 'currency',
            currency: {
              fallbackValue: '$100.99',
              code: 'USD',
              amount1000: 100990,
            },
          },
          {
            type: 'date_time',
            dateTime: {
              fallbackValue: 'February 25, 1977',
              dayOfWeek: 5,
              year: 1977,
              month: 2,
              dayOfMonth: 25,
              hour: 15,
              minute: 33,
              calendar: 'GREGORIAN',
            },
          }
        ],
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendMessageTemplateMedia(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send Message Template Interactive

Before sending a message template, you need to create one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) for more information. If your account is not verified yet, you can use one of our [pre-approved templates](https://www.facebook.com/business/help/722393685250070).

To send an interactive message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with `type=template`. Then, add a template object with your chosen button.

Interactive message templates expand the content you can send recipients beyond the standard message template and media messages template types to include interactive buttons using the components object. There are two types of predefined buttons offered:

* Call-to-Action — Allows your customer to call a phone number and visit a website.
* Quick Reply — Allows your customer to return a simple text message.

These buttons can be attached to text messages or media messages. Once your interactive message templates have been created and approved, you can use them in notification messages as well as customer service/care messages.

## Message Objects

Interactive message templates can contain the following `Message Objects`:

* [Template Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#template-object)
* [Component Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#components-object)
* [Parameter Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#parameter-object)
* [Currency Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#currency-object)
* [Date_Time Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#date-time-object)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendMessageTemplateInteractive(
  body: SendMessageTemplateInteractiveRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendInteractiveMessageTemplate>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMessageTemplateInteractiveRequest`](../../doc/models/send-message-template-interactive-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendInteractiveMessageTemplate`](../../doc/models/send-interactive-message-template.md).

## Example Usage

```ts
const body: SendMessageTemplateInteractiveRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'template-name',
    language: {
      code: 'language-and-locale-code',
    },
    components: [
      {
        type: 'header',
        parameters: [
          {
            type: 'image',
            image: {
              link: 'http(s)://the-image-url',
            },
          }
        ],
      },
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: 'text-string',
          },
          {
            type: 'currency',
            currency: {
              fallbackValue: '$100.99',
              code: 'USD',
              amount1000: 100990,
            },
          },
          {
            type: 'date_time',
            dateTime: {
              fallbackValue: 'February 25, 1977',
              dayOfWeek: 5,
              year: 1977,
              month: 2,
              dayOfMonth: 25,
              hour: 15,
              minute: 33,
              calendar: 'GREGORIAN',
            },
          }
        ],
      },
      {
        type: 'button',
        parameters: [
          {
            type: 'payload',
            payload: 'aGlzIHRoaXMgaXMgY29v',
          }
        ],
        subType: 'quick_reply',
        index: '0',
      },
      {
        type: 'button',
        parameters: [
          {
            type: 'payload',
            payload: '9rwnB8RbYmPF5t2Mn09x4h',
          }
        ],
        subType: 'quick_reply',
        index: '1',
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendMessageTemplateInteractive(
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
      "input": "48XXXXXXXXX",
      "wa_id": "48XXXXXXXXX "
    }
  ],
  "messages": [
    {
      "id": "wamid.gBGGSFcCNEOPAgkO_KJ55r4w_ww"
    }
  ]
}
```


# Send List Message

To send a list message, make a **POST** call to `/messages` and attach a message object with **`type`** = `interactive`. Then, set the **`type`** of the `interactive` object = **`list`**. Finally, include the corresponding **`interactive`** object.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

```ts
async sendListMessage(
  body: SendListMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendListMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendListMessageRequest`](../../doc/models/send-list-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendListMessage`](../../doc/models/send-list-message.md).

## Example Usage

```ts
const body: SendListMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'list',
    header: {
      type: 'text',
      text: '<HEADER_TEXT>',
    },
    body: {
      text: '<BODY_TEXT>',
    },
    footer: {
      text: '<FOOTER_TEXT>',
    },
    action: {
      button: '<BUTTON_TEXT>',
      sections: [
        {
          title: '<LIST_SECTION_1_TITLE>',
          rows: [
            {
              id: '<LIST_SECTION_1_ROW_1_ID>',
              title: '<SECTION_1_ROW_1_TITLE>',
              description: '<SECTION_1_ROW_1_DESC>',
            },
            {
              id: '<LIST_SECTION_1_ROW_2_ID>',
              title: '<SECTION_1_ROW_2_TITLE>',
              description: '<SECTION_1_ROW_2_DESC>',
            }
          ],
        },
        {
          title: '<LIST_SECTION_2_TITLE>',
          rows: [
            {
              id: '<LIST_SECTION_2_ROW_1_ID>',
              title: '<SECTION_2_ROW_1_TITLE>',
              description: '<SECTION_2_ROW_1_DESC>',
            },
            {
              id: '<LIST_SECTION_2_ROW_2_ID>',
              title: '<SECTION_2_ROW_2_TITLE>',
              description: '<SECTION_2_ROW_2_DESC>',
            }
          ],
        }
      ],
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendListMessage(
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply to List Message

To send a list message, make a **POST** call to `/messages` and attach a message object with **`type`** = `interactive`. Then, set the **`type`** of the `interactive` object = **`list`**. Finally, include the corresponding **`interactive`** object.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

```ts
async sendReplyToListMessage(
  body: SendReplyToListMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyToListMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyToListMessageRequest`](../../doc/models/send-reply-to-list-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyToListMessage`](../../doc/models/send-reply-to-list-message.md).

## Example Usage

```ts
const body: SendReplyToListMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  context: {
    messageId: '<MSGID_OF_PREV_MSG>',
  },
  type: 'interactive',
  interactive: {
    type: 'list',
    header: {
      type: 'text',
      text: '<HEADER_TEXT>',
    },
    body: {
      text: '<BODY_TEXT>',
    },
    footer: {
      text: '<FOOTER_TEXT>',
    },
    action: {
      button: '<BUTTON_TEXT>',
      sections: [
        {
          title: '<LIST_SECTION_1_TITLE>',
          rows: [
            {
              id: '<LIST_SECTION_1_ROW_1_ID>',
              title: '<SECTION_1_ROW_1_TITLE>',
              description: '<SECTION_1_ROW_1_DESC>',
            },
            {
              id: '<LIST_SECTION_1_ROW_2_ID>',
              title: '<SECTION_1_ROW_2_TITLE>',
              description: '<SECTION_1_ROW_2_DESC>',
            }
          ],
        },
        {
          title: '<LIST_SECTION_2_TITLE>',
          rows: [
            {
              id: '<LIST_SECTION_2_ROW_1_ID>',
              title: '<SECTION_2_ROW_1_TITLE>',
              description: '<SECTION_2_ROW_1_DESC>',
            },
            {
              id: '<LIST_SECTION_2_ROW_2_ID>',
              title: '<SECTION_2_ROW_2_TITLE>',
              description: '<SECTION_2_ROW_2_DESC>',
            }
          ],
        }
      ],
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyToListMessage(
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
      "input": "15555551234",
      "wa_id": "<WHATSAPP_ID>"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Send Reply Button

To send interactive messages, make a **POST** call to `/PHONE_NUMBER_ID/messages`(see [Get Phone Number](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers)) and attach a message object with **`type`**\=`interactive`. Then, add an **`interactive object`**.

For more reference information about **`interactive`** objects, see [Interactive Object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object).

## Response

A successful response includes an object with an identifier prefixed with wamid. Use the ID listed after wamid to track your message status.

```ts
async sendReplyButton(
  body: SendReplyButtonRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendReplyButton>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendReplyButtonRequest`](../../doc/models/send-reply-button-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendReplyButton`](../../doc/models/send-reply-button.md).

## Example Usage

```ts
const body: SendReplyButtonRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'button',
    body: {
      text: '<BUTTON_TEXT>',
    },
    action: {
      buttons: [
        {
          type: 'reply',
          reply: {
            id: '<UNIQUE_BUTTON_ID_1>',
            title: '<BUTTON_TITLE_1>',
          },
        },
        {
          type: 'reply',
          reply: {
            id: '<UNIQUE_BUTTON_ID_2>',
            title: '<BUTTON_TITLE_2>',
          },
        }
      ],
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendReplyButton(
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
      "input": "PHONE_NUMBER",
      "wa_id": "WHATSAPP_ID"
    }
  ],
  "messages": [
    {
      "id": "wamid.ID"
    }
  ]
}
```


# Mark Message as Read

When you receive an incoming message from Webhooks, you could use messages endpoint to change the status of it to read.  
We recommend marking incoming messages as read within 30 days of receipt.  
**Note**: you cannot mark outgoing messages you sent as read.

You need to obtain the **`message_id`** of the incoming message from Webhooks.

For a more in depth guide for marking messages as read, see [Guide: Mark Messages as Read](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/mark-message-as-read).

```ts
async markMessageAsRead(
  body: MarkMessageAsReadRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MarkMessageAsRead>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MarkMessageAsReadRequest`](../../doc/models/mark-message-as-read-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MarkMessageAsRead`](../../doc/models/mark-message-as-read.md).

## Example Usage

```ts
const body: MarkMessageAsReadRequest = {
  messagingProduct: 'whatsapp',
  status: 'read',
  messageId: '<INCOMING_MSG_ID>',
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.markMessageAsRead(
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


# Send Single Product Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```ts
async sendSingleProductMessage(
  body: SendSingleProductMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendSingleProductMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSingleProductMessageRequest`](../../doc/models/send-single-product-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendSingleProductMessage`](../../doc/models/send-single-product-message.md).

## Example Usage

```ts
const body: SendSingleProductMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'product',
    body: {
      text: '<OPTIONAL_BODY_TEXT>',
    },
    footer: {
      text: '<OPTIONAL_FOOTER_TEXT>',
    },
    action: {
      catalogId: '367025965434465',
      productRetailerId: '<ID_TEST_ITEM_1>',
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendSingleProductMessage(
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


# Send Multi-Product Message

To send a multi-product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Multi-Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For multi-product messages set this value to `"product_list"` |

```ts
async sendMultiProductMessage(
  body: SendMultiProductMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendMultiProductMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendMultiProductMessageRequest`](../../doc/models/send-multi-product-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendMultiProductMessage`](../../doc/models/send-multi-product-message.md).

## Example Usage

```ts
const body: SendMultiProductMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'product_list',
    header: {
      type: '<HEADER_TYPE>',
      text: '<YOUR_TEXT_HEADER_CONTENT>',
    },
    body: {
      text: '<YOUR_TEXT_BODY_CONTENT>',
    },
    footer: {
      text: '<YOUR_TEXT_FOOTER_CONTENT>',
    },
    action: {
      catalogId: '146265584024623',
      sections: [
        {
          title: '<SECTION1_TITLE>',
          productItems: [
            {
              productRetailerId: '<YOUR_PRODUCT1_SKU_IN_CATALOG>',
            },
            {
              productRetailerId: '<YOUR_SECOND_PRODUCT1_SKU_IN_CATALOG>',
            }
          ],
        },
        {
          title: '<SECTION2_TITLE>',
          productItems: [
            {
              productRetailerId: '<YOUR_PRODUCT2_SKU_IN_CATALOG>',
            },
            {
              productRetailerId: '<YOUR_SECOND_PRODUCT2_SKU_IN_CATALOG>',
            }
          ],
        }
      ],
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendMultiProductMessage(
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


# Send Catalog Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```ts
async sendCatalogMessage(
  body: SendCatalogMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse2>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendCatalogMessageRequest`](../../doc/models/send-catalog-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse2`](../../doc/models/example-response-2.md).

## Example Usage

```ts
const body: SendCatalogMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'interactive',
  interactive: {
    type: 'catalog_message',
    body: {
      text: 'Hello! Thanks for your interest. Ordering is easy. Just visit our catalog and add items to purchase.',
    },
    action: {
      name: 'catalog_message',
      parameters: {
        thumbnailProductRetailerId: '2lc20305pt',
      },
    },
    footer: {
      text: 'Best grocery deals on WhatsApp!',
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendCatalogMessage(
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
      "input": "+16505551234",
      "wa_id": "16505551234"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgARGBI3NDMzMjc2N0VDNUVFNURBQzQA"
    }
  ]
}
```


# Send Catalog Template Message

To send a single product message, make a **POST** call to the **`/{{Version}}/phone_number/messages`** endpoint.

This request uses an **`interactive`** object and parameter **`type`** should be set to `interactive`. The **`interactive`** parameter must also be set to the **`interactive`** object associated with the single product message.

### Parameters

| Name | Description |
| --- | --- |
| **`messaging_product`** | **Required**.<br/>Always set this value to `"whatsapp"`. |
| **`recipient_type`** | **Optional**.<br/> Currently, you can only send messages to individuals. Set this value to `"individual"`. <br/><br/>**Default**: `individual` |
| **`to`** | **Required**. <br/> WhatsApp ID or phone number for the person you want to send a message to.<br></br>See [Phone Numbers, Formatting](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/phone-numbers#formatting) for more information. |
| **`type`** | **Required**.<br/> To send single product messages, set this string value to `"interactive"`. |
| **`interactive`** | **Required**. <br/> The [interactive object](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#interactive-object) associated with the single product message. |

### Interactive Object Parameters specific to Single Product Messages

| Name | Description |
| --- | --- |
| **`type`** | **Required**.<br/>Specifies the type of interactive object. For single product messages set this value to `"product"`.|
| **`action`** | **Required**.<br/> |

```ts
async sendCatalogTemplateMessage(
  body: SendCatalogTemplateMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse2>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendCatalogTemplateMessageRequest`](../../doc/models/send-catalog-template-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse2`](../../doc/models/example-response-2.md).

## Example Usage

```ts
const body: SendCatalogTemplateMessageRequest = {
  messagingProduct: 'whatsapp',
  recipientType: 'individual',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'intro_catalog_offer',
    language: {
      code: 'en_US',
    },
    components: [
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: '100',
          },
          {
            type: 'text',
            text: '400',
          },
          {
            type: 'text',
            text: '3',
          }
        ],
      },
      {
        type: 'button',
        parameters: [
          {
            type: 'action',
            action: {
              thumbnailProductRetailerId: '2lc20305pt',
            },
          }
        ],
        subType: 'CATALOG',
        index: 0,
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await messagesController.sendCatalogTemplateMessage(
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
      "input": "+16505551234",
      "wa_id": "16505551234"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgARGBJCOTY3NDc0NDFDRUI3NTA0Q0UA"
    }
  ]
}
```

