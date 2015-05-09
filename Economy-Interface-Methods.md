## EconomyManager API Methods

This page provides a list of all the methods that are found in EconomyManager's Economy interface. These methods are declared by EconomyManager, but overwritten by the economy plugin installed on the server.

##### getEconomyName()

**Arguments:** `none`

**Return Type:** `String`

Returns the name of the economy system


***


##### currencyNameSingular()

**Arguments:** `none`

**Return Type:** `String`

Returns the singular name of the currency


***


##### currencyNamePlural()

**Arguments:** `none`

**Return Type:** `String`

Returns the plural name of the currency


***


##### setBalance(String name, double balance)

**Arguments:** `player name, amount of currency`

**Return Type:** `EconomyResponse`

Sets the balance of the specified player to the specified amount. Returns an EconomyResponse based on if the method failed or succeeded.


***


##### getBalance(String name)

**Arguments:** `player name`

**Return Type:** `double`

Returns the balance of the specified player


***


##### addCurrency(String name, double amount)

**Arguments:** `player name, amount of currency`

**Return Type:** `EconomyResponse`

Adds the specified amount of currency to the specified player's balance. Returns an EconomyResponse based on if the method failed or succeeded.


***


##### removeCurrency(String name, double amount)

**Arguments:** `player name, amount of currency`

**Return Type:** `EconomyResponse`

Removes the specified amount of currency from the specified player's balance. Returns an EconomyResponse based on if the method failed or succeeded.


***


##### hasAccount(String name)

**Arguments:** `player name`

**Return Type:** `boolean`

Returns a boolean based on if the player exists within the economy plugin's database