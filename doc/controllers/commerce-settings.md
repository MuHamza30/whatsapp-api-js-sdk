# Commerce Settings

```ts
const commerceSettingsController = new CommerceSettingsController(client);
```

## Class Name

`CommerceSettingsController`

## Methods

* [Get Commerce Settings](../../doc/controllers/commerce-settings.md#get-commerce-settings)
* [Set or Update Commerce Settings](../../doc/controllers/commerce-settings.md#set-or-update-commerce-settings)


# Get Commerce Settings

- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services) (Cloud API)
- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/on-premises/guides/commerce-guides) (On-Premises API)
- Endpoint reference: [WhatsApp Business Phone Number > WhatsApp Commerce Settings](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/whatsapp_commerce_settings)

```ts
async getCommerceSettings(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse19>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse19`](../../doc/models/example-response-19.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await commerceSettingsController.getCommerceSettings(phoneNumberID);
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
      "is_cart_enabled": true,
      "is_catalog_visible": true,
      "id": "527759822865714"
    }
  ]
}
```


# Set or Update Commerce Settings

- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/cloud-api/guides/sell-products-and-services) (Cloud API)
- Guide: [Sell Products & Services](https://developers.facebook.com/docs/whatsapp/on-premises/guides/commerce-guides) (On-Premises API)
- Endpoint reference: [WhatsApp Business Phone Number > WhatsApp Commerce Settings](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/whatsapp_commerce_settings)

```ts
async setOrUpdateCommerceSettings(
  isCartEnabled: boolean,
  isCatalogVisible: boolean,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExampleResponse16>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isCartEnabled` | `boolean` | Query, Required | - |
| `isCatalogVisible` | `boolean` | Query, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExampleResponse16`](../../doc/models/example-response-16.md).

## Example Usage

```ts
const isCartEnabled = true;

const isCatalogVisible = true;

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await commerceSettingsController.setOrUpdateCommerceSettings(
    isCartEnabled,
    isCatalogVisible,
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

