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
- [NuGet](https://www.nuget.org/packages/r6-marketplace)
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
- [Constructor](Important#Constructor)
- [Authenticate](Important#Authenticate)
- [TokenRefresher](Important#setuptokenrefreshing)

### Endpoints

#### ItemInfoEndpoints
- [GetItem](ItemInfoEndpoints#GetItem)
- [GetItemPriceHistory](ItemInfoEndpoints#GetItemPriceHistory)

#### TransactionsEndpoints
- [GetActiveOrders](TransactionsEndpoints#GetActiveOrders)
- [GetOrdersHistory](TransactionsEndpoints#GetOrdersHistory)
- [CreateSellOrder](TransactionsEndpoints#CreateSellOrder)
- [CreateBuyOrder](TransactionsEndpoints#CreateBuyOrder)

#### AccountEndpoints
- [GetBalance](AccountEndpoints#GetBalance)
- [GetInventory](AccountEndpoints#GetInventory)
- [GetInventoryValue](AccountEndpoints#GetInventoryValue)

#### SearchEndpoints
- [SearchItem](SearchEndpoints#searchitem)
- [GetSearchTags](SearchEndpoints#GetSearchTags)

## Events

#### AccountEvents
- [SetupInventoryPolling](AccountEvents#SetupInventoryPolling)
- [OnInventoryItemAdded](AccountEvents#OnInventoryItemAdded)
- [OnInventoryItemRemoved](AccountEvents#OnInventoryItemRemoved)
#### TokenRefresher
- [OnTokenRefreshed](TokenRefresher#ontokenrefreshed)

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