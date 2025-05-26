### Constructor

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| httpClient      | `HttpClient?` | false    | `null` | HttpClient if you wish to use a custom one.                         |
| token        | `string?` | false    | `null` | Your Ubisoft account token beginning with "Ubi_v1 t=". Optional. Use if you have one already.                                              |

```c#
r6_marketplace.R6MarketplaceClient client = new R6MarketplaceClient();
```

Don't forget to [authenticate](#Authenticate) if you don't pass your token at this step.

---

### Authenticate

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| email      | `string` | true    |  | Your email.  |
| password        | `string` | true    |  | Your password.  |

#### Returns
Your token. It's used internally, but is returned in case you want to save it somewhere.

```c#
string token = await client.Authenticate("email", "password");
```

---

### SetupTokenRefreshing

#### Options

| Param           | Type          | Required | Default | Description                                                           |
| --------------- | ------------- | -------- | ------- | --------------------------------------------------------------------- |
| enabled   | `bool` | false    | `true` | Enable (`true`) or disable (`false`) the token refresher.  |

```c#
client.SetupTokenRefreshing(true);
```