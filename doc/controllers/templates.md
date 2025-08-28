# Templates

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)

```ts
const templatesController = new TemplatesController(client);
```

## Class Name

`TemplatesController`

## Methods

* [Get Template by ID Default Fields](../../doc/controllers/templates.md#get-template-by-id-default-fields)
* [Get Template by Name Default Fields](../../doc/controllers/templates.md#get-template-by-name-default-fields)
* [Get All Templates Default Fields](../../doc/controllers/templates.md#get-all-templates-default-fields)
* [Get Namespace](../../doc/controllers/templates.md#get-namespace)
* [Create Authentication Template W OTP Copy Code Button](../../doc/controllers/templates.md#create-authentication-template-w-otp-copy-code-button)
* [Create Authentication Template W OTP One-Tap Autofill Button](../../doc/controllers/templates.md#create-authentication-template-w-otp-one-tap-autofill-button)
* [Create Catalog Template](../../doc/controllers/templates.md#create-catalog-template)
* [Create Multi-Product Message Template](../../doc/controllers/templates.md#create-multi-product-message-template)
* [Create Template W Text Header Text Body Text Footer and 2 Quick Reply Buttons](../../doc/controllers/templates.md#create-template-w-text-header-text-body-text-footer-and-2-quick-reply-buttons)
* [Create Template W Image Header Text Body Text Footer and 2 Call-to-Action Buttons](../../doc/controllers/templates.md#create-template-w-image-header-text-body-text-footer-and-2-call-to-action-buttons)
* [Create Template W Location Header Text Body Text Footer and a Website Buttons](../../doc/controllers/templates.md#create-template-w-location-header-text-body-text-footer-and-a-website-buttons)
* [Create Template W Document Header Text Body a Phone Number Button and a URL Button](../../doc/controllers/templates.md#create-template-w-document-header-text-body-a-phone-number-button-and-a-url-button)
* [Edit Template](../../doc/controllers/templates.md#edit-template)
* [Delete Template by Name](../../doc/controllers/templates.md#delete-template-by-name)
* [Delete Template by ID](../../doc/controllers/templates.md#delete-template-by-id)


# Get Template by ID Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Message Template](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-hsm/)

```ts
async getTemplateByIDDefaultFields(
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse4>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse4`](../../doc/models/example-response-4.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await templatesController.getTemplateByIDDefaultFields();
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
  "name": "2023_april_promo",
  "components": [
    {
      "type": "HEADER",
      "format": "TEXT",
      "text": "Fall Sale"
    },
    {
      "type": "BODY",
      "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
      "example": {
        "body_text": [
          [
            "Mark",
            "FALL25"
          ]
        ]
      }
    },
    {
      "type": "FOOTER",
      "text": "Not interested in any of our sales? Tap Stop Promotions"
    },
    {
      "type": "BUTTONS",
      "buttons": [
        {
          "type": "QUICK_REPLY",
          "text": "Stop promotions"
        }
      ]
    }
  ],
  "language": "en_US",
  "status": "APPROVED",
  "category": "MARKETING",
  "id": "920070352646140"
}
```


# Get Template by Name Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async getTemplateByNameDefaultFields(
  name: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse5>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse5`](../../doc/models/example-response-5.md).

## Example Usage

```ts
const name = '<TEMPLATE_NAME>';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.getTemplateByNameDefaultFields(
    name,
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
      "name": "2023_april_promo",
      "components": [
        {
          "type": "HEADER",
          "format": "TEXT",
          "text": "Fall Sale"
        },
        {
          "type": "BODY",
          "text": "Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!",
          "example": {
            "body_text": [
              [
                "Mark",
                "FALL25"
              ]
            ]
          }
        },
        {
          "type": "FOOTER",
          "text": "Not interested in any of our sales? Tap Stop Promotions"
        },
        {
          "type": "BUTTONS",
          "buttons": [
            {
              "type": "QUICK_REPLY",
              "text": "Stop promotions"
            }
          ]
        }
      ],
      "language": "en_US",
      "status": "REJECTED",
      "category": "MARKETING",
      "id": "920070352646140"
    }
  ],
  "paging": {
    "cursors": {
      "before": "MAZDZD",
      "after": "MjQZD"
    }
  }
}
```


# Get All Templates Default Fields

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async getAllTemplatesDefaultFields(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse6>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse6`](../../doc/models/example-response-6.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.getAllTemplatesDefaultFields(wABAID);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Get Namespace

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async getNamespace(
  fields: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse7>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse7`](../../doc/models/example-response-7.md).

## Example Usage

```ts
const fields = 'message_template_namespace';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.getNamespace(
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
  "message_template_namespace": "58e6d318_b627_4112_b9c7_2961197553ea",
  "id": "104996122399160"
}
```


# Create Authentication Template W OTP Copy Code Button

- Guide: [Authentication Templates with OTP Buttons](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createAuthenticationTemplateWOTPCopyCodeButton(
  body: CreateAuthenticationTemplateWOTPCopyCodeButtonRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAuthenticationTemplateWOTPCopyCodeButtonRequest`](../../doc/models/create-authentication-template-wotp-copy-code-button-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateAuthenticationTemplateWOTPCopyCodeButtonRequest = {
  name: 'authentication_code_copy_code_button',
  language: 'en_US',
  category: 'AUTHENTICATION',
  components: [
    {
      type: 'BODY',
      addSecurityRecommendation: true,
    },
    {
      type: 'FOOTER',
      codeExpirationMinutes: 10,
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'OTP',
          otpType: 'COPY_CODE',
          text: 'Copy Code',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createAuthenticationTemplateWOTPCopyCodeButton(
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
  "id": "1473688840035974",
  "status": "APPROVED",
  "category": "AUTHENTICATION"
}
```


# Create Authentication Template W OTP One-Tap Autofill Button

- Guide: [Authentication Templates with OTP Buttons](https://developers.facebook.com/docs/whatsapp/business-management-api/authentication-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createAuthenticationTemplateWOTPOneTapAutofillButton(
  body: CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest`](../../doc/models/create-authentication-template-wotp-one-tap-autofill-button-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateAuthenticationTemplateWOTPOneTapAutofillButtonRequest = {
  name: 'authentication_code_autofill_button',
  language: 'en_US',
  category: 'AUTHENTICATION',
  components: [
    {
      type: 'BODY',
      addSecurityRecommendation: true,
    },
    {
      type: 'FOOTER',
      codeExpirationMinutes: 10,
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'OTP',
          otpType: 'ONE_TAP',
          text: 'Copy Code',
          autofillText: 'Autofill',
          packageName: 'com.example.luckyshrub',
          signatureHash: 'K8a%2FAINcGX7',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createAuthenticationTemplateWOTPOneTapAutofillButton(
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
  "id": "771761447905391",
  "status": "APPROVED",
  "category": "AUTHENTICATION"
}
```


# Create Catalog Template

- Guide: [Catalog Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/catalog-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createCatalogTemplate(
  body: CreateCatalogTemplateRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCatalogTemplateRequest`](../../doc/models/create-catalog-template-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateCatalogTemplateRequest = {
  name: 'intro_catalog_offer',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'BODY',
      text: 'Now shop for your favourite products right here on WhatsApp! Get Rs {{1}} off on all orders above {{2}}Rs! Valid for your first {{3}} orders placed on WhatsApp!',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
    },
    {
      type: 'FOOTER',
      text: 'Best grocery deals on WhatsApp!',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'CATALOG',
          text: 'View catalog',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createCatalogTemplate(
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
  "category": "MARKETING",
  "id": "188720130491317",
  "status": "PENDING"
}
```


# Create Multi-Product Message Template

- Guide: [Multi-Product Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates/mpm-templates)
- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createMultiProductMessageTemplate(
  body: CreateMultiProductMessageTemplateRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateMultiProductMessageTemplateRequest`](../../doc/models/create-multi-product-message-template-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateMultiProductMessageTemplateRequest = {
  name: 'abandoned_cart',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'HEADER',
      format: 'TEXT',
      text: 'Forget something {{1}}?',
      example: {
        headerText: [
          'Pablo'
        ],
      },
    },
    {
      type: 'BODY',
      text: 'Looks like you left some items in your cart! Use code {{1}} and you can get 10% off of all of them!',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'MPM',
          text: 'View items',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createMultiProductMessageTemplate(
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
  "id": "1986030731777856",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Text Header Text Body Text Footer and 2 Quick Reply Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtons(
  body: CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest`](../../doc/models/create-template-w-text-header-text-body-text-footer-and-2-quick-reply-buttons-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtonsRequest = {
  name: 'seasonal_promotion_text_only',
  language: 'en',
  category: 'MARKETING',
  components: [
    {
      type: 'HEADER',
      format: 'TEXT',
      text: 'Our {{1}} is on!',
      example: {
        headerText: [
          'Summer Sale'
        ],
      },
    },
    {
      type: 'BODY',
      text: 'Shop now through {{1}} and use code {{2}} to get {{3}} off of all merchandise.',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
    },
    {
      type: 'FOOTER',
      text: 'Use the buttons below to manage your marketing subscriptions',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'QUICK_REPLY',
          text: 'Unsubcribe from Promos',
        },
        {
          type: 'QUICK_REPLY',
          text: 'Unsubscribe from All',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createTemplateWTextHeaderTextBodyTextFooterAnd2QuickReplyButtons(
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
  "id": "1627019861106475",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Image Header Text Body Text Footer and 2 Call-to-Action Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtons(
  body: CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest`](../../doc/models/create-template-w-image-header-text-body-text-footer-and-2-call-to-action-buttons-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtonsRequest = {
  name: 'limited_time_offer_tuscan_getaway_2023',
  language: 'en_US',
  category: 'MARKETING',
  components: [
    {
      type: 'HEADER',
      format: 'IMAGE',
      example: {
        headerHandle: [
          '4::aW...'
        ],
      },
    },
    {
      type: 'BODY',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
      text: 'Hi {{1}}! For a limited time only you can get our {{2}} for as low as {{3}}. Tap the Offer Details button for more information.',
    },
    {
      type: 'FOOTER',
      text: 'Offer valid until May 31, 2023',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'PHONE_NUMBER',
          text: 'Call',
          phoneNumber: '15550051310',
        },
        {
          type: 'URL',
          text: 'Shop Now',
          url: 'https://www.examplesite.com/shop?promo={{1}}',
          example: [
            'summer2023'
          ],
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createTemplateWImageHeaderTextBodyTextFooterAnd2CallToActionButtons(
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
  "id": "558456123149285",
  "status": "PENDING",
  "category": "MARKETING"
}
```


# Create Template W Location Header Text Body Text Footer and a Website Buttons

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtons(
  body: CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest`](../../doc/models/create-template-w-location-header-text-body-text-footer-and-a-website-buttons-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtonsRequest = {
  name: 'order_delivery_update',
  language: 'en_US',
  category: 'UTILITY',
  components: [
    {
      type: 'HEADER',
      format: 'LOCATION',
    },
    {
      type: 'BODY',
      text: 'Good news {{1}}! Your order #{{2}} is on its way to the location above. Thank you for your order!',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
    },
    {
      type: 'FOOTER',
      text: 'To stop receiving delivery updates, tap the button below.',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'QUICK_REPLY',
          text: 'Stop Delivery Updates',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createTemplateWLocationHeaderTextBodyTextFooterAndAWebsiteButtons(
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
  "id": "1667192013751005",
  "status": "PENDING",
  "category": "UTILITY"
}
```


# Create Template W Document Header Text Body a Phone Number Button and a URL Button

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async createTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButton(
  body: CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse8>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest`](../../doc/models/create-template-w-document-header-text-body-a-phone-number-button-and-aurl-button-request.md) | Body, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse8`](../../doc/models/example-response-8.md).

## Example Usage

```ts
const body: CreateTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButtonRequest = {
  name: 'order_confirmation',
  language: 'en_US',
  category: 'UTILITY',
  components: [
    {
      type: 'HEADER',
      format: 'DOCUMENT',
      example: {
        headerHandle: [
          '4::YXBwbGljYXRpb24vcGRm:ARZVv4zuogJMxmAdS3_6T4o_K4ll2806avA7rWpikisTzYPsXXUeKk0REjS-hIM1rYrizHD7rQXj951TKgUFblgd_BDWVROCwRkg9Vhjj-cHNQ:e:1681237341:634974688087057:100089620928913:ARa1ZDhwbLZM3EENeeg'
        ],
      },
    },
    {
      type: 'BODY',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
      text: 'Thank you for your order, {{1}}! Your order number is {{2}}. Tap the PDF linked above to view your receipt. If you have any questions, please use the buttons below to contact support. Thanks again!',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'PHONE_NUMBER',
          text: 'Call',
          phoneNumber: '16467043595',
        },
        {
          type: 'URL',
          text: 'Contact Support',
          url: 'https://www.examplesite.com/support',
        }
      ],
    }
  ],
};

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.createTemplateWDocumentHeaderTextBodyAPhoneNumberButtonAndAURLButton(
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
  "id": "1689556908129832",
  "status": "PENDING",
  "category": "UTILITY"
}
```


# Edit Template

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Message Template](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-hsm/)

```ts
async editTemplate(
  body: EditTemplateRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`EditTemplateRequest`](../../doc/models/edit-template-request.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse16`](../../doc/models/example-response-16.md).

## Example Usage

```ts
const body: EditTemplateRequest = {
  name: '2023_april_promo',
  components: [
    {
      type: 'HEADER',
      format: 'TEXT',
      text: 'Fall Sale',
    },
    {
      type: 'BODY',
      text: 'Hi {{1}}, our Fall Sale is on! Use promo code {{2}} Get an extra 25% off every order above $350!',
      example: {
        bodyText: [
          'Liquid error: Object of type 'System.Object[]' cannot be converted to type 'System.String'.'
        ],
      },
    },
    {
      type: 'FOOTER',
      text: 'Not interested in any of our sales? Tap Stop Promotions',
    },
    {
      type: 'BUTTONS',
      buttons: [
        {
          type: 'QUICK_REPLY',
          text: 'Stop promotions',
        }
      ],
    }
  ],
  language: 'en_US',
  category: 'MARKETING',
};

try {
  const { result, ...httpResponse } = await templatesController.editTemplate(body);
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


# Delete Template by Name

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async deleteTemplateByName(
  name: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Query, Required | - |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse16`](../../doc/models/example-response-16.md).

## Example Usage

```ts
const name = '<TEMPLATE_NAME>';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.deleteTemplateByName(
    name,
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
  "success": true
}
```


# Delete Template by ID

- Guide: [Message Templates](https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates)
- Guide: [How To Monitor Quality Signals](https://developers.facebook.com/docs/whatsapp/guides/how-to-monitor-quality-signals)
- Endpoint reference: [WhatsApp Business Account > Message Templates](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account/message_templates/)

```ts
async deleteTemplateByID(
  hsmId: string,
  name: string,
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hsmId` | `string` | Query, Required | Template ID |
| `name` | `string` | Query, Required | Template name |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse16`](../../doc/models/example-response-16.md).

## Example Usage

```ts
const hsmId = '<HSM_ID>';

const name = '<NAME>';

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await templatesController.deleteTemplateByID(
    hsmId,
    name,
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
  "success": true
}
```

