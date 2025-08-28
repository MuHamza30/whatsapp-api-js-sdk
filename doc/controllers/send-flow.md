# Send Flow

```ts
const sendFlowController = new SendFlowController(client);
```

## Class Name

`SendFlowController`

## Methods

* [Send Draft Flow by Name](../../doc/controllers/send-flow.md#send-draft-flow-by-name)
* [Send Draft Flow by ID](../../doc/controllers/send-flow.md#send-draft-flow-by-id)
* [Send Published Flow by Name](../../doc/controllers/send-flow.md#send-published-flow-by-name)
* [Send Published Flow by ID](../../doc/controllers/send-flow.md#send-published-flow-by-id)
* [Create Flow Template Message by Name](../../doc/controllers/send-flow.md#create-flow-template-message-by-name)
* [Create Flow Template Message by Flow JSON](../../doc/controllers/send-flow.md#create-flow-template-message-by-flow-json)
* [Create Flow Template Message by ID](../../doc/controllers/send-flow.md#create-flow-template-message-by-id)
* [Send Flow Template Message](../../doc/controllers/send-flow.md#send-flow-template-message)


# Send Draft Flow by Name

Flow messages won't be delivered to unsupported WhatsApp versions

```ts
async sendDraftFlowByName(
  body: SendDraftFlowByNameRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendDraftFlowByName>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDraftFlowByNameRequest`](../../doc/models/send-draft-flow-by-name-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendDraftFlowByName`](../../doc/models/send-draft-flow-by-name.md).

## Example Usage

```ts
const body: SendDraftFlowByNameRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  recipientType: 'individual',
  type: 'interactive',
  interactive: {
    type: 'flow',
    header: {
      type: 'text',
      text: 'Not shown in draft mode',
    },
    body: {
      text: 'Not shown in draft mode',
    },
    footer: {
      text: 'Not shown in draft mode',
    },
    action: {
      name: 'flow',
      parameters: {
        flowMessageVersion: '3',
        flowAction: 'navigate',
        flowToken: '<FLOW_TOKEN>',
        flowName: '{{Flow-Name}}',
        flowCta: 'Not shown in draft mode',
        mode: 'draft',
        flowActionPayload: {
          screen: '<SCREEN_ID>',
          data: {
            cUSTOMKEY: '<CUSTOM_VALUE>',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await sendFlowController.sendDraftFlowByName(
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Draft Flow by ID

Flow messages won't be delivered to unsupported WhatsApp versions

```ts
async sendDraftFlowByID(
  body: SendDraftFlowByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendDraftFlowByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendDraftFlowByIDRequest`](../../doc/models/send-draft-flow-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendDraftFlowByID`](../../doc/models/send-draft-flow-by-id.md).

## Example Usage

```ts
const body: SendDraftFlowByIDRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  recipientType: 'individual',
  type: 'interactive',
  interactive: {
    type: 'flow',
    header: {
      type: 'text',
      text: 'Not shown in draft mode',
    },
    body: {
      text: 'Not shown in draft mode',
    },
    footer: {
      text: 'Not shown in draft mode',
    },
    action: {
      name: 'flow',
      parameters: {
        flowMessageVersion: '3',
        flowAction: 'navigate',
        flowToken: '<FLOW_TOKEN>',
        flowId: '{{Flow-ID}}',
        flowCta: 'Not shown in draft mode',
        mode: 'draft',
        flowActionPayload: {
          screen: '<SCREEN_ID>',
          data: {
            cUSTOMKEY: '<CUSTOM_VALUE>',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await sendFlowController.sendDraftFlowByID(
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Published Flow by Name

Flow messages won't be delivered to unsupported WhatsApp versions

```ts
async sendPublishedFlowByName(
  body: SendPublishedFlowByNameRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendPublishedFlowByName>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendPublishedFlowByNameRequest`](../../doc/models/send-published-flow-by-name-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendPublishedFlowByName`](../../doc/models/send-published-flow-by-name.md).

## Example Usage

```ts
const body: SendPublishedFlowByNameRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  recipientType: 'individual',
  type: 'interactive',
  interactive: {
    type: 'flow',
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
      name: 'flow',
      parameters: {
        flowMessageVersion: '3',
        flowAction: 'navigate',
        flowToken: '<FLOW_TOKEN>',
        flowName: '{{Flow-Name}}',
        flowCta: 'Open Flow!',
        flowActionPayload: {
          screen: '<SCREEN_ID>',
          data: {
            cUSTOMKEY: '<CUSTOM_VALUE>',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await sendFlowController.sendPublishedFlowByName(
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Send Published Flow by ID

Flow messages won't be delivered to unsupported WhatsApp versions

```ts
async sendPublishedFlowByID(
  body: SendPublishedFlowByIDRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendPublishedFlowByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendPublishedFlowByIDRequest`](../../doc/models/send-published-flow-by-id-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendPublishedFlowByID`](../../doc/models/send-published-flow-by-id.md).

## Example Usage

```ts
const body: SendPublishedFlowByIDRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  recipientType: 'individual',
  type: 'interactive',
  interactive: {
    type: 'flow',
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
      name: 'flow',
      parameters: {
        flowMessageVersion: '3',
        flowAction: 'navigate',
        flowToken: '<FLOW_TOKEN>',
        flowId: '{{Flow-ID}}',
        flowCta: 'Open Flow!',
        flowActionPayload: {
          screen: '<SCREEN_ID>',
          data: {
            cUSTOMKEY: '<CUSTOM_VALUE>',
          },
        },
      },
    },
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await sendFlowController.sendPublishedFlowByID(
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```


# Create Flow Template Message by Name

```ts
async createFlowTemplateMessageByName(
  body: CreateFlowTemplateMessageByNameRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreateFlowTemplateMessageByName>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByNameRequest`](../../doc/models/create-flow-template-message-by-name-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreateFlowTemplateMessageByName`](../../doc/models/create-flow-template-message-by-name.md).

## Example Usage

```ts
const body: CreateFlowTemplateMessageByNameRequest = {
  name: '<TEMPLATE_NAME>',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'body',
      text: 'Check out this new offer',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'FLOW',
          text: 'Check out this offer!',
          flowName: '{{Flow-Name}}',
          navigateScreen: '<SCREEN_ID>',
          flowAction: 'navigate',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await sendFlowController.createFlowTemplateMessageByName(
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Flow Template Message by Flow JSON

```ts
async createFlowTemplateMessageByFlowJSON(
  body: CreateFlowTemplateMessageByFlowJSONRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreateFlowTemplateMessageByFlowJSON>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByFlowJSONRequest`](../../doc/models/create-flow-template-message-by-flow-json-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreateFlowTemplateMessageByFlowJSON`](../../doc/models/create-flow-template-message-by-flow-json.md).

## Example Usage

```ts
const body: CreateFlowTemplateMessageByFlowJSONRequest = {
  name: '<TEMPLATE_NAME>',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'body',
      text: 'Check out this new offer',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'FLOW',
          text: 'Check out this offer!',
          flowJson: '{"version":"5.0","screens":[{"id":"WELCOME_SCREEN","layout":{"type":"SingleColumnLayout","children":[{"type":"TextHeading","text":"Hello World"},{"type":"Footer","label":"Complete","on-click-action":{"name":"complete","payload":{}}}]},"title":"Welcome","terminal":true,"success":true,"data":{}}]}',
          navigateScreen: 'WELCOME_SCREEN',
          flowAction: 'navigate',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await sendFlowController.createFlowTemplateMessageByFlowJSON(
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Flow Template Message by ID

```ts
async createFlowTemplateMessageByID(
  body: CreateFlowTemplateMessageByIDRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreateFlowTemplateMessageByID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateFlowTemplateMessageByIDRequest`](../../doc/models/create-flow-template-message-by-id-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreateFlowTemplateMessageByID`](../../doc/models/create-flow-template-message-by-id.md).

## Example Usage

```ts
const body: CreateFlowTemplateMessageByIDRequest = {
  name: '<TEMPLATE_NAME>',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'body',
      text: 'Check out this new offer',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'FLOW',
          text: 'Check out this offer!',
          flowId: '{{Flow-ID}}',
          navigateScreen: '<SCREEN_ID>',
          flowAction: 'navigate',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await sendFlowController.createFlowTemplateMessageByID(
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
  "id": "template-1",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Send Flow Template Message

```ts
async sendFlowTemplateMessage(
  body: SendFlowTemplateMessageRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SendFlowTemplateMessage>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SendFlowTemplateMessageRequest`](../../doc/models/send-flow-template-message-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SendFlowTemplateMessage`](../../doc/models/send-flow-template-message.md).

## Example Usage

```ts
const body: SendFlowTemplateMessageRequest = {
  messagingProduct: 'whatsapp',
  to: '{{Recipient-Phone-Number}}',
  type: 'template',
  template: {
    name: '<TEMPLATE_NAME>',
    language: {
      code: 'en_US',
    },
    components: [
      {
        type: 'button',
        subType: 'flow',
        index: '0',
        parameters: [
          {
            type: 'action',
            action: {
              flowToken: '<FLOW_TOKEN>',
              flowActionData: {
                cUSTOMKEY: '<CUSTOM_VALUE>',
              },
            },
          }
        ],
      }
    ],
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await sendFlowController.sendFlowTemplateMessage(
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
      "input": "18055555555",
      "wa_id": "18055555555"
    }
  ],
  "messages": [
    {
      "id": "wamid.HBgL..."
    }
  ]
}
```

