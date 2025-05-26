### GetItem

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| itemId      | `string` | true    |  | The ID of the item.  |
| lang        | `Data.Local` | false    | `Data.Local.en` | The language to return metadata in.  |

#### Returns
An [Item](types/Item.md#item) instance or `null` if nothing was found.

```c#
Item? item = await client.ItemInfoEndpoints.GetItem("dcde67d3-2bdd-4598-61ac-a0c7d849f2b6", r6_marketplace.Utils.Data.Local.de)
```

---

### GetItemPriceHistory

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| itemId      | `string` | true    |  | The ID of the item.  |

#### Returns
An [ItemPriceHistory](types/ItemPriceHistory.md#itempricehistory--ienumerableitempricehistoryentry) instance or `null` if nothing was found.

```c#
Item? item = await client.ItemInfoEndpoints.GetItemPriceHistory("dcde67d3-2bdd-4598-61ac-a0c7d849f2b6")
```