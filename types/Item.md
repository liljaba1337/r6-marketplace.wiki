# Item

## Fields

| Field | Type      | Notes     |
| --------------- | --- | ------------- |
| ID  | `string` |  |
| Name | `string` |  |
| AssetUrl | [ImageUri](ImageUri.md#imageuri) | The URI to the picture of the item. |
| Type | `string` |  |
| Tags | `List<string>` | Weapon name is usually at index 0, release year/season at index 3, and rarity at index 5. I'm not sure about the consistency of this yet, so they are not supported natively. |
| LastSoldAtPrice | `int` | `0` if there aren't any sales. |
| LastSoldAtTime | `DateTime?` | `null` if there aren't any sales. |
| SellOrdersStats | OrdersStats? |  |
| BuyOrdersStats | OrdersStats? |  |

---

## Methods

### GetMarketplaceURL

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| lang      | `Utils.Data.Local` | false    | `Utils.Data.Local.en` | The language to return metadata in.  |

#### Returns
`https://www.ubisoft.com/{lang.Format()}/game/rainbow-six/siege/marketplace?route=buy%2Fitem-details&itemId={ID}`

---

### Equals
Compares IDs.

---

# PurchasableItem : [Item](#item)

## Methods

### Buy

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| price        | `int` | true    |  | The price you want to buy this item for. (10 - 1.000.000)  |

#### Returns
An Order instance.

---

### InstantBuy

Instantly buy this item for the lowest sell order price.

#### Returns
An Order instance.

---

# SellableItem : [Item](#item)

## Methods

### Sell

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| price        | `int` | true    |  | The price you want to sell this item for. (10 - 1.000.000)  |

#### Returns
An Order instance.

---

### InstantSell

Instantly sell this item for the highest buy order price.

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| offset        | `int` | false    | 0 | Amount to add to or subtract from the base price.  |

#### Returns
An Order instance.

---

### BestPriceSell

Sell the item for 1 credit lower price than the current lowest sell order (undercut the market).

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| offset        | `int` | false    | 0 | Amount to add to or subtract from the base price.  |

#### Returns
An Order instance.

---