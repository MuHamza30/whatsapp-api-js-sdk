
# Section 2

## Structure

`Section2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string` | Required | - |
| `productItems` | [`ProductItem[]`](../../doc/models/product-item.md) | Required | - |

## Example (as JSON)

```json
{
  "title": "<SECTION1_TITLE>",
  "product_items": [
    {
      "product_retailer_id": "<YOUR_PRODUCT1_SKU_IN_CATALOG>"
    },
    {
      "product_retailer_id": "<YOUR_SECOND_PRODUCT1_SKU_IN_CATALOG>"
    }
  ]
}
```

