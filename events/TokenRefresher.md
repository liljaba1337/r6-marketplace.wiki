### OnTokenRefreshed

#### Options

| Type          | Description     |
| --------------- | ------------- |
| `string` | Old token. |
| `string` | New token. |
| `DateTime` | Expiration date. |

```c#
client.OnTokenRefreshed += (oldToken, newToken, expDate) =>
{
    Console.WriteLine($"Token refreshed: {newToken}");
};
```