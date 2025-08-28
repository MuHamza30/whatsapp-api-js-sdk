
# Data 19

## Structure

`Data19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entityName` | `string` | Required | - |
| `entityType` | `string` | Required | - |
| `isRegistered` | `boolean` | Required | - |
| `grievanceOfficerDetails` | [`GrievanceOfficerDetails`](../../doc/models/grievance-officer-details.md) | Required | - |
| `customerCareDetails` | [`CustomerCareDetails`](../../doc/models/customer-care-details.md) | Required | - |
| `messagingProduct` | `string` | Required | - |

## Example (as JSON)

```json
{
  "entity_name": "Lucky Shrub",
  "entity_type": "Partnership",
  "is_registered": true,
  "grievance_officer_details": {
    "name": "Chandravati P.",
    "email": "chandravati@luckyshrub.com",
    "landline_number": "+913857614343",
    "mobile_number": "+913854559033"
  },
  "customer_care_details": {
    "email": "support@luckyshrub.com",
    "landline_number": "+913857614343",
    "mobile_number": "+913854559033"
  },
  "messaging_product": "whatsapp"
}
```

