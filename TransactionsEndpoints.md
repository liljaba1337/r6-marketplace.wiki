### GetActiveOrders

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| limit      | `int` | false    | 40 | The number of orders to return.  |
| offset        | `int` | false    | 0 | The number of orders to skip before returning results.  |
| local        | `Data.Local` | false    | `Data.Local.en` | The language to return metadata in.  |

> [ℹ️] You can't have more than 10 active orders at a time, so I don't understand the point of the first argument in the API. But since it's there, I thought it might be useful to include it in my package.

#### Returns
An `IReadOnlyList` of [Order](types/Order.md#order) instances or `null`/empty list if nothing was found/you don't have access to the marketplace.

```c#
IReadOnlyList<Order>? orders = await client.TransactionsEndpoints.GetActiveOrders();
```

---

### GetOrdersHistory

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| limit      | `int` | false    | 40 | The number of orders to return.  |
| offset        | `int` | false    | 0 | The number of orders to skip before returning results.  |
| local        | `Data.Local` | false    | `Data.Local.en` | The language to return metadata in.  |

#### Returns
An `IReadOnlyList` of [HistoryOrder](types/Order.md#historyorder--order) instances or `null`/empty list if nothing was found/you don't have access to the marketplace.

```c#
IReadOnlyList<HistoryOrder>? orders = await client.TransactionsEndpoints.GetOrdersHistory();
```

---

### CreateSellOrder

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| itemid      | `string` | true    |  | The ID of the item.  |
| price        | `int` | true    |  | The price you want to sell this item for. (10 - 1.000.000)  |
| local        | `Data.Local` | false    | `Data.Local.en` | The language to return metadata in.  |

#### Returns
An [Order](types/Order.md#order) instance.

```c#
Order order = await client.TransactionsEndpoints.CreateSellOrder("dcde67d3-2bdd-4598-61ac-a0c7d849f2b6", 4141);
```

---

### CreateBuyOrder

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| itemid      | `string` | true    |  | The ID of the item.  |
| price        | `int` | true    |  | The price you want to buy this item for. (10 - 1.000.000)  |
| local        | `Data.Local` | false    | `Data.Local.en` | The language to return metadata in.  |

#### Returns
An [Order](types/Order.md#order) instance.

```c#
Order order = await client.TransactionsEndpoints.CreateBuyOrder("dcde67d3-2bdd-4598-61ac-a0c7d849f2b6", 4141);
```

---

### CancelOrder

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| orderId      | `string` | true    |  | The ID of the order.  |

```c#
await client.TransactionsEndpoints.CancelOrder("dcde67d3-2bdd-4598-61ac-a0c7d849f2b6");
```