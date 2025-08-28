# Block Users

```ts
const blockUsersController = new BlockUsersController(client);
```

## Class Name

`BlockUsersController`

## Methods

* [Get Blocked Users](../../doc/controllers/block-users.md#get-blocked-users)
* [Block User S](../../doc/controllers/block-users.md#block-user-s)
* [Unblock User S](../../doc/controllers/block-users.md#unblock-user-s)


# Get Blocked Users

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [GET WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Reading)

```ts
async getBlockedUsers(
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetBlockedUsers>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetBlockedUsers`](../../doc/models/get-blocked-users.md).

## Example Usage

```ts
const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await blockUsersController.getBlockedUsers(phoneNumberID);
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
      "messaging_product": "whatsapp",
      "wa_id": "16505551234"
    }
  ],
  "paging": {
    "cursors": {
      "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD",
      "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3Mzc2Nzk2ODgzODM1ODQifQZDZD"
    }
  }
}
```


# Block User S

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [POST WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Creating)

```ts
async blockUserS(
  body: BlockUserSRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<BlockUserS>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`BlockUserSRequest`](../../doc/models/block-user-s-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`BlockUserS`](../../doc/models/block-user-s.md).

## Example Usage

```ts
const body: BlockUserSRequest = {
  messagingProduct: 'whatsapp',
  blockUsers: [
    {
      user: '{{Recipient-Phone-Number}}',
    }
  ],
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await blockUsersController.blockUserS(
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
  "block_users": {
    "added_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```


# Unblock User S

- Guide: [Block Users](https://developers.facebook.com/docs/whatsapp/cloud-api/block-users)

- Endpoint reference: [DELETE WhatsApp Buiness Phone Number &gt; block_users](https://developers.facebook.com/docs/graph-api/reference/whats-app-business-account-to-number-current-status/block_users/#Deleting)

```ts
async unblockUserS(
  body: UnblockUserSRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UnblockUserS>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UnblockUserSRequest`](../../doc/models/unblock-user-s-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UnblockUserS`](../../doc/models/unblock-user-s.md).

## Example Usage

```ts
const body: UnblockUserSRequest = {
  messagingProduct: 'whatsapp',
  blockUsers: [
    {
      user: '{{Recipient-Phone-Number}}',
    }
  ],
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await blockUsersController.unblockUserS(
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
  "block_users": {
    "removed_users": [
      {
        "input": "+16505551234",
        "wa_id": "16505551234"
      }
    ]
  }
}
```

