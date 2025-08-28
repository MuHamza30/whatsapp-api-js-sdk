# On Prem Account Migration

```ts
const onPremAccountMigrationController = new OnPremAccountMigrationController(client);
```

## Class Name

`OnPremAccountMigrationController`


# Migrate Account

To migrate your account, make a **POST** call to the **`/{{Phone-Number-ID}}/register`** endpoint and include the parameters listed below.

Your request may take as long as 15 seconds to finish. During this period, your on-premise deployment is automatically disconnected from WhatsApp server and shutdown; the business account will start up in the cloud-hosted service at the same time. After the request finishes successfully, you can send messages immediately.

## Request Parameters

| Name                  | Description               |
|-----------------------|---------------------------|
|**`messaging_product`**| **Required**.<br/>Messaging service used for the request. For account migration, always use `"whatsapp"`.
| **`pin`**             |**Required**.<br/>A 6-digit pin you have previously set up — See [Set Two-Step Verification](https://developers.facebook.com/docs/whatsapp/cloud-api/reference/two-step-verification) If you use the wrong pin, your on-premise deployment will be down and will be disconnected from the WhatsApp servers.<br/>If you haven't set up or you have disabled two-step verification, provide a random 6-digit pin in the request, and this will be used to enable two-step verification in the WhatsApp Business Cloud-Based API. |
|**`backup.data`** | **Required**.<br/>The data value you get when you backup your on-premise deployment. This contains the account registration info and application settings. <br/>For more information, see [Backup and Restore](https://developers.facebook.com/docs/whatsapp/api/settings/backup-and-restore) to backup your on-premise implementation. |
|**`backup.password`** | **Required**.<br/>The password you used in the backup API of your On-Premise deployment.|

```ts
async migrateAccount(
  body: MigrateAccountRequest,
  phoneNumberID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MigrateAccount>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`MigrateAccountRequest`](../../doc/models/migrate-account-request.md) | Body, Required | - |
| `phoneNumberID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MigrateAccount`](../../doc/models/migrate-account.md).

## Example Usage

```ts
const body: MigrateAccountRequest = {
  messagingProduct: 'whatsapp',
  pin: '6-digit-pin',
  backup: {
    data: 'backup_data',
    password: 'password',
  },
};

const phoneNumberID = 'Phone-Number-ID6';

try {
  const { result, ...httpResponse } = await onPremAccountMigrationController.migrateAccount(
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
  "success": "true"
}
```

