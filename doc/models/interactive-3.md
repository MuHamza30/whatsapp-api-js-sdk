
# Interactive 3

## Structure

`Interactive3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required | - |
| `body` | [`Body`](../../doc/models/body.md) | Required | - |
| `footer` | [`Footer`](../../doc/models/footer.md) | Required | - |
| `action` | [`Action3`](../../doc/models/action-3.md) | Required | - |

## Example (as JSON)

```json
{
  "type": "product",
  "body": {
    "text": "<OPTIONAL_BODY_TEXT>"
  },
  "footer": {
    "text": "<OPTIONAL_FOOTER_TEXT>"
  },
  "action": {
    "catalog_id": "367025965434465",
    "product_retailer_id": "<ID_TEST_ITEM_1>"
  }
}
```

