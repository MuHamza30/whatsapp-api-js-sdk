
# Get Flow

## Structure

`GetFlow`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | - |
| `name` | `string` | Required | - |
| `categories` | `string[]` | Required | - |
| `preview` | [`Preview`](../../doc/models/preview.md) | Required | - |
| `status` | `string` | Required | - |
| `validationErrors` | `string[]` | Required | - |
| `jsonVersion` | `string` | Required | - |
| `dataApiVersion` | `string` | Required | - |
| `dataChannelUri` | `string` | Required | - |
| `healthStatus` | [`HealthStatus`](../../doc/models/health-status.md) | Required | - |
| `whatsappBusinessAccount` | [`WhatsappBusinessAccount`](../../doc/models/whatsapp-business-account.md) | Required | - |
| `application` | [`Application`](../../doc/models/application.md) | Required | - |

## Example (as JSON)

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
        "can_send_message": "AVAILABLE",
        "errors": [
          {
            "error_code": 214,
            "error_description": "error_description2",
            "possible_solution": "possible_solution2"
          },
          {
            "error_code": 214,
            "error_description": "error_description2",
            "possible_solution": "possible_solution2"
          }
        ]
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
        "can_send_message": "AVAILABLE",
        "errors": [
          {
            "error_code": 214,
            "error_description": "error_description2",
            "possible_solution": "possible_solution2"
          },
          {
            "error_code": 214,
            "error_description": "error_description2",
            "possible_solution": "possible_solution2"
          }
        ]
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

