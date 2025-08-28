# Examples

```ts
const examplesController = new ExamplesController(client);
```

## Class Name

`ExamplesController`

## Methods

* [Send Sample Text Message](../../doc/controllers/examples.md#send-sample-text-message)
* [Send Sample Shipping Confirmation Template](../../doc/controllers/examples.md#send-sample-shipping-confirmation-template)
* [Send Sample Issue Resolution Template](../../doc/controllers/examples.md#send-sample-issue-resolution-template)


# Send Sample Text Message

You need to create a message template before you can send one. See [Create Template Using the WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation#step-1--create-template-using-the-whatsapp-manager) for more information. If your account is not verified yet, you can use one of our pre-approved templates.

To send a text-based message template, make a **POST** call to **`/{{Phone-Number-ID}}/messages`** and attach a message object with type = `template`. Then, add a template object.

## Prerequisites

- You need to create a message template through [WhatsApp Manager](https://developers.facebook.com/docs/whatsapp/message-templates/creation) or [BM API](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates#creating-message-templates)
- For an unverified account, we have already [pre-created message templates](https://www.facebook.com/business/help/722393685250070) for you to use.

## Message Objects

Message templates can contain the following `Message Objects`:

* [Template Object](#fb5ad9b7-7991-443a-a1b5-97fdc5731673)
* [Language Object](#d9272e38-c3db-458c-a23b-07953abc73a40)
* [Component Object](#8225365a-acb8-48c7-8e57-079dfc532865)
* [Parameter Object](#fe8db07c-27ad-49f3-bf33-472ee302c136)
* [Currency Object](#424b70af-ced8-456d-b1e1-1360c5afb9e9)
* [Date_Time Object](#ec955b05-7bd4-4273-ad87-ae755b580f6e)

## Response

A successful response includes an object with an identifier prefixed with **`wamid`**.

```ts
async sendSampleTextMessage(
  body: SendSampleTextMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendSampleTextMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleTextMessageRequest`](../../doc/models/send-sample-text-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendSampleTextMessage`](../../doc/models/send-sample-text-message.md).

## Example Usage

```ts
const body: SendSampleTextMessageRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-WA-ID}}',
  type: 'template',
  template: {
    name: 'hello_world',
    language: {
      code: 'en_US',
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await examplesController.sendSampleTextMessage(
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


# Send Sample Shipping Confirmation Template

```ts
async sendSampleShippingConfirmationTemplate(
  body: SendSampleShippingConfirmationTemplateRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendSampleShippingConfirmationTemplate>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleShippingConfirmationTemplateRequest`](../../doc/models/send-sample-shipping-confirmation-template-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendSampleShippingConfirmationTemplate`](../../doc/models/send-sample-shipping-confirmation-template.md).

## Example Usage

```ts
const body: SendSampleShippingConfirmationTemplateRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'sample_shipping_confirmation',
    language: {
      code: 'en_US',
      policy: 'deterministic',
    },
    components: [
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: '2',
          }
        ],
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await examplesController.sendSampleShippingConfirmationTemplate(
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


# Send Sample Issue Resolution Template

```ts
async sendSampleIssueResolutionTemplate(
  body: SendSampleIssueResolutionTemplateRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendSampleIssueResolutionTemplateRequest`](../../doc/models/send-sample-issue-resolution-template-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const body: SendSampleIssueResolutionTemplateRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: 'sample_issue_resolution',
    language: {
      code: 'en_US',
      policy: 'deterministic',
    },
    components: [
      {
        type: 'body',
        parameters: [
          {
            type: 'text',
            text: '*Mr. Jones*',
          }
        ],
      },
      {
        type: 'button',
        parameters: [
          {
            type: 'text',
            text: 'Yes',
          }
        ],
        subType: 'quick_reply',
        index: 0,
      },
      {
        type: 'button',
        parameters: [
          {
            type: 'text',
            text: 'No',
          }
        ],
        subType: 'quick_reply',
        index: 1,
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await examplesController.sendSampleIssueResolutionTemplate(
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

