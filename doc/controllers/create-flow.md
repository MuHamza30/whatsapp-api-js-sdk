# Create Flow

```ts
const createFlowController = new CreateFlowController(client);
```

## Class Name

`CreateFlowController`

## Methods

* [Create Flow](../../doc/controllers/create-flow.md#create-flow)
* [Migrate Flows](../../doc/controllers/create-flow.md#migrate-flows)
* [Get Flow](../../doc/controllers/create-flow.md#get-flow)
* [Get Preview URL](../../doc/controllers/create-flow.md#get-preview-url)
* [List Flows](../../doc/controllers/create-flow.md#list-flows)


# Create Flow

Creates a new flow. To clone an existing flow you can add the parameter

`"clone_flow_id": "original-flow-id"`

```ts
async createFlow(
  name: string,
  categories: string[],
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreateFlow>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Form, Required | - |
| `categories` | `string[]` | Form, Required | A list of Flow categories. Multiple values are possible, but at least one is required. Choose the values which represent your business use case.<br><br>Possible values: "SIGN_UP", "SIGN_IN", "APPOINTMENT_BOOKING", "LEAD_GENERATION", "CONTACT_US", "CUSTOMER_SUPPORT", "SURVEY", "OTHER" |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreateFlow`](../../doc/models/create-flow.md).

## Example Usage

```ts
const name = '<FLOW_NAME>';

const categories: string[] = [
  'OTHER'
];

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await createFlowController.createFlow(
    name,
    categories,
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
  "id": "flow-1"
}
```


# Migrate Flows

Creates a copy of existing flows from source WABA to destination WABA with the same names.

```ts
async migrateFlows(
  sourceWabaId: string,
  sourceFlowNames: string[],
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MigrateFlows>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sourceWabaId` | `string` | Form, Required | The ID of the source WABA from which the flows will be copied |
| `sourceFlowNames` | `string[]` | Form, Required | [Optional] The names of the flows that will be copied from the source WABA. If not specified, all flows in the source WABA will be copied |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MigrateFlows`](../../doc/models/migrate-flows.md).

## Example Usage

```ts
const sourceWabaId = '<SOURCE_WABA_ID>';

const sourceFlowNames: string[] = [
  'appointment',
  'leadgen'
];

const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await createFlowController.migrateFlows(
    sourceWabaId,
    sourceFlowNames,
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
  "migrated_flows": [
    {
      "source_id": "source-flow-1",
      "source_name": "appointment",
      "migrated_id": "dest-flow-1"
    }
  ],
  "failed_flows": [
    {
      "source_name": "leadgen",
      "error_code": "4233041",
      "error_message": "Flows Migration Error: Flow name not found in source WABA."
    }
  ]
}
```


# Get Flow

Can request specific fields by enabling the \`fields\` query param

```ts
async getFlow(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetFlow>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | Return specific fields in the response |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetFlow`](../../doc/models/get-flow.md).

## Example Usage

```ts
const fields = 'id,name,categories,preview,status,validation_errors,json_version,data_api_version,data_channel_uri,health_status,whatsapp_business_account,application';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await createFlowController.getFlow(
    fields,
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
  "id": "flow-1",
  "name": "my first flow",
  "categories": [
    "OTHER"
  ],
  "preview": {
    "preview_url": "https://business.facebook.com/wa/manage/flows/55000..../preview/?token=b9d6.....",
    "expires_at": "2023-05-21T11:18:09+0000"
  },
  "status": "DRAFT",
  "validation_errors": [],
  "json_version": "2.1",
  "data_api_version": "3.0",
  "data_channel_uri": "https://example.com",
  "health_status": {
    "can_send_message": "BLOCKED",
    "entities": [
      {
        "entity_type": "FLOW",
        "id": "flow-1",
        "can_send_message": "AVAILABLE"
      },
      {
        "entity_type": "WABA",
        "id": "waba-1",
        "can_send_message": "BLOCKED",
        "errors": [
          {
            "error_code": 141006,
            "error_description": "There is an error with the payment method. This will block business initiated conversations.",
            "possible_solution": "There was an error with your payment method. Please add a new payment method to the account."
          },
          {
            "error_code": 141014,
            "error_description": "The WABA is banned.",
            "possible_solution": "Please visit Business Support Home for more details (https://business.facebook.com/accountquality) on how to appeal the ban."
          }
        ]
      },
      {
        "entity_type": "BUSINESS",
        "id": "business-1",
        "can_send_message": "LIMITED",
        "errors": [
          {
            "error_code": 141010,
            "error_description": "The Business has not passed business verification.",
            "possible_solution": "Visit business settings and start or resolve the business verification request."
          }
        ]
      },
      {
        "entity_type": "APP",
        "id": "app-1",
        "can_send_message": "AVAILABLE"
      }
    ]
  },
  "whatsapp_business_account": {
    "id": "waba-1",
    "name": "My Awesome WABA",
    "timezone_id": "54",
    "business_type": "ent",
    "message_template_namespace": "namespace-1"
  },
  "application": {
    "link": "https://www.facebook.com/games/?app_id=app-1",
    "name": "My Awesome App",
    "id": "app-1"
  }
}
```


# Get Preview URL

Returns link to web page with preview of the flow. The link has an expiry time which is returned in the response. The same link will be returned as long as it's still valid, a new link will be generated when it expires.

To generate a new link and invalidate the existing link, set

`fields=preview.invalidate(true)`

```ts
async getPreviewURL(
  fields: string,
  flowID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<GetPreviewURL>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fields` | `string` | Query, Required | Set to true to generate a new preview link and expire old link |
| `flowID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GetPreviewURL`](../../doc/models/get-preview-url.md).

## Example Usage

```ts
const fields = 'preview.invalidate(false)';

const flowID = 'Flow-ID4';

try {
  const { result, ...httpResponse } = await createFlowController.getPreviewURL(
    fields,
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
  "preview": {
    "preview_url": "https://business.facebook.com/wa/manage/flows/550.../preview/?token=b9d6....",
    "expires_at": "2023-05-21T11:18:09+0000"
  },
  "id": "flow-1"
}
```


# List Flows

```ts
async listFlows(
  wABAID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ListFlows>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wABAID` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ListFlows`](../../doc/models/list-flows.md).

## Example Usage

```ts
const wABAID = 'WABA-ID2';

try {
  const { result, ...httpResponse } = await createFlowController.listFlows(wABAID);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

