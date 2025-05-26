Welcome to the r6-marketplace wiki!
## Table of Contents

- [Links](#Links)
- [Installation](#Installation)
- [Example](#Example)
- [Credit](#Events)
- [Methods](#Methods)
- [Q&A](#qa)

## Links

- [GitHub](https://github.com/liljaba1337/r6-marketplace)
- [NuGet](#)
- [Releases](https://github.com/liljaba1337/r6-marketplace/releases)
- [Changelog](#)

## Installation

```sh
# Command Line
dotnet add package r6-marketplace
# Visual Studio NuGet Package Manager
Install-Package r6-marketplace
```

## Example

<!-- START_SECTION:EXAMPLE -->

```c#
using r6_marketplace;
using r6_marketplace.Endpoints;

namespace Example
{
    class Program
    {
        static async Task Main(string[] args)
        {
            r6_marketplace.R6MarketplaceClient client = new r6_marketplace.R6MarketplaceClient();
            await client.Authenticate("email", "password");

            int balance = await client.AccountEndpoints.GetBalance();

            var inventory = await client.AccountEndpoints.GetInventory(
                limit: 500
            );

            var totalValue = inventory.GetInventoryValue();
            Console.WriteLine($"Total value: {totalValue.TotalValue}");
            Console.WriteLine($"Total value without fees: {totalValue.TotalValueWithoutFee}");
        }
    }
}
```

<!-- END_SECTION:EXAMPLE -->

## Methods

### Important
- [Constructor](Important.md#Constructor)
- [Authenticate](Important.md#Authenticate)
- [TokenRefresher](Important.md#setuptokenrefreshing)

### Endpoints

#### ItemInfoEndpoints
- [GetItem](ItemInfoEndpoints.md#GetItem)
- [GetItemPriceHistory](ItemInfoEndpoints.md#GetItemPriceHistory)

#### TransactionsEndpoints
- [GetActiveOrders](TransactionsEndpoints.md#GetActiveOrders)
- [GetOrdersHistory](TransactionsEndpoints.md#GetOrdersHistory)
- [CreateSellOrder](TransactionsEndpoints.md#CreateSellOrder)
- [CreateBuyOrder](TransactionsEndpoints.md#CreateBuyOrder)

#### AccountEndpoints
- [GetBalance](AccountEndpoints.md#GetBalance)
- [GetInventory](AccountEndpoints.md#GetInventory)
- [GetInventoryValue](AccountEndpoints.md#GetInventoryValue)

#### SearchEndpoints
- [SearchItem](SearchEndpoints.md#searchitem)
- [GetSearchTags](SearchEndpoints.md#GetSearchTags)

## Events

#### AccountEvents
- [SetupInventoryPolling](events/AccountEvents.md#SetupInventoryPolling)
- [OnInventoryItemAdded](events/AccountEvents.md#OnInventoryItemAdded)
- [OnInventoryItemRemoved](events/AccountEvents.md#OnInventoryItemRemoved)
#### TokenRefresher
- [OnTokenRefreshed](events/TokenRefresher.md#ontokenrefreshed)

---

## Q&A

**Q: Do I need to provide my account credentials?**

**A: Yes. Ubisoft requires authorization for all requests.**
However, advanced users can use their existing token instead of providing credentials. If you don’t need selling or buying functions, I recommend creating an alternate account.


**Q: Do I need to have marketplace access on my account?**

**A: Not for all methods.**
Only the selling and buying (and maybe inventory) methods require marketplace access.

---

The design was inspired by [danielwerg/r6api.js](https://github.com/danielwerg/r6api.js)!