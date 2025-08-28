# Update Flow

```ts
const updateFlowController = new UpdateFlowController(client);
```

## Class Name

`UpdateFlowController`

## Methods

* [Update Flow JSON](../../doc/controllers/update-flow.md#update-flow-json)
* [Publish Flow](../../doc/controllers/update-flow.md#publish-flow)
* [Update Flow Metadata](../../doc/controllers/update-flow.md#update-flow-metadata)
* [List Assets Get Flow JSON URL](../../doc/controllers/update-flow.md#list-assets-get-flow-json-url)
* [Deprecate Flow](../../doc/controllers/update-flow.md#deprecate-flow)
* [Delete Flow](../../doc/controllers/update-flow.md#delete-flow)


# Update Flow JSON

Used to upload a flow JSON file with the flow content. Refer to flow JSON documentation here [https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson](https://developers.facebook.com/docs/whatsapp/flows/reference/flowjson)

The file must be attached as from data. The response will include any validation errors in the JSON file

```ts
async updateFlowJSON(
  file: FileWrapper,
  name: string,
  assetType: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UploadFlowJSONAsset>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileWrapper` | Form, Required | - |
| `name` | `string` | Form, Required | - |
| `assetType` | `string` | Form, Required | - |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UploadFlowJSONAsset`](../../doc/models/upload-flow-json-asset.md).

## Example Usage

```ts
const file = new FileWrapper(fs.createReadStream('dummy_file'));

const name = 'flow.json';

const assetType = 'FLOW_JSON';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.updateFlowJSON(
    file,
    name,
    assetType,
    flowID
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
  "success": true,
  "validation_errors": [
    {
      "error": "INVALID_PROPERTY",
      "error_type": "JSON_SCHEMA_ERROR",
      "message": "The property \"initial-text\" cannot be specified at \"$root/screens/0/layout/children/2/children/0\".",
      "line_start": 46,
      "line_end": 46,
      "column_start": 17,
      "column_end": 30
    }
  ]
}
```


# Publish Flow

Updates the status of the flow as "PUBLISHED". This action is not reversible. The flow and its assets become immutable once published. To update the flow, you must create a new flow and specify the previous flow id as the \`clone_flow_id\` parameter

```ts
async publishFlow(
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PublishFlow>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PublishFlow`](../../doc/models/publish-flow.md).

## Example Usage

```ts
const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.publishFlow(flowID);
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


# Update Flow Metadata

```ts
async updateFlowMetadata(
  name: string,
  categories: string[],
  endpointUri: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UpdateFlowMetadata>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Form, Required | - |
| `categories` | `string[]` | Form, Required | A list of Flow categories. Multiple values are possible, but at least one is required. Choose the values which represent your business use case.<br><br>Allowed values: "SIGN_UP", "SIGN_IN", "APPOINTMENT_BOOKING", "LEAD_GENERATION", "CONTACT_US", "CUSTOMER_SUPPORT", "SURVEY", "OTHER" |
| `endpointUri` | `string` | Form, Required | Endpoint URI for the Flow |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UpdateFlowMetadata`](../../doc/models/update-flow-metadata.md).

## Example Usage

```ts
const name = '<NEW_FLOW_NAME>';

const categories: string[] = [
  'OTHER'
];

const endpointUri = 'https://example.com';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.updateFlowMetadata(
    name,
    categories,
    endpointUri,
    flowID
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


# List Assets Get Flow JSON URL

Returns all assets attached to the flow. Currently only FLOW_JSON asset is supported

```ts
async listAssetsGetFlowJSONURL(
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListAssets>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListAssets`](../../doc/models/list-assets.md).

## Example Usage

```ts
const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.listAssetsGetFlowJSONURL(flowID);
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
      "name": "flow.json",
      "asset_type": "FLOW_JSON",
      "download_url": "https://scontent.xx.fbcdn.net/m1/v/t0.57323-24/An_Hq0jnfJ..."
    }
  ],
  "paging": {
    "cursors": {
      "before": "QVFIU...",
      "after": "QVFIU..."
    }
  }
}
```


# Deprecate Flow

Updates the status of the flow as "DEPRECATED". This action is not reversible. Only a published flow can be deprecated to prevent sending or opening it.

```ts
async deprecateFlow(
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DeprecateFlow>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DeprecateFlow`](../../doc/models/deprecate-flow.md).

## Example Usage

```ts
const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.deprecateFlow(flowID);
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


# Delete Flow

Deletes the flow entirely. This action is not reversible. Only a DRAFT flow can be deleted.

```ts
async deleteFlow(
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DeleteFlow>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DeleteFlow`](../../doc/models/delete-flow.md).

## Example Usage

```ts
const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await updateFlowController.deleteFlow(flowID);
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

