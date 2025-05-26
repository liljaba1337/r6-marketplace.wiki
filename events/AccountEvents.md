### SetupInventoryPolling

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| enabled      | `bool` | false    | `true` | Enable (`true`) or disable (`false`) the polling.  |
| frequency        | `int` | false    | 60 | Polling interval in seconds.  |

> ⚠️ Low frequency values (< 3) may cause overlapping calls under certain conditions.

#### Returns
An `IReadOnlyList` of [PurchasableItem](../types/Item.md#purchasableitem--item) instances or an empty list if nothing was found.

```c#
client.AccountEvents.SetupInventoryPolling(true, 30);
```

---

### OnInventoryItemAdded

#### Options

| Type          | Description     |
| --------------- | ------------- |
| [SellableItem](../types/Item.md#sellableitem--item) | The item that appeared in the inventory. |

```c#
client.AccountEvents.OnInventoryItemAdded += item =>
{
    Console.WriteLine($"New item added to inventory: {item.Name} ({item.ID})");
};
```

---

### OnInventoryItemRemoved

#### Options

| Type          | Description     |
| --------------- | ------------- |
| [Item](../types/Item.md#item) | The item that was removed from the inventory. |

```c#
client.AccountEvents.OnInventoryItemRemoved += item =>
{
    Console.WriteLine($"Item removed: {item.Name} ({item.ID})");
};
```