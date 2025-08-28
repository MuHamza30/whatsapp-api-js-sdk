
# Component 3

## Structure

`Component3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `parameters` | [`Parameters1[]`](../../doc/models/parameters-1.md) | Required | - |
| `subType` | `string \| undefined` | Optional | - |
| `index` | `number \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "type": "body",
  "parameters": [
    {
      "type": "text",
      "text": "100",
      "action": {
        "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
      }
    },
    {
      "type": "text",
      "text": "400",
      "action": {
        "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
      }
    },
    {
      "type": "text",
      "text": "3",
      "action": {
        "thumbnail_product_retailer_id": "thumbnail_product_retailer_id8"
      }
    }
  ],
  "sub_type": "sub_type8",
  "index": 84
}
```

