## EconomyManager API Methods

This page provides a list of all the methods that are found in EconomyManager's API.

##### registerEconomy(Economy economy)

**Arguments:** `instance of the Economy interface`

**Return Type:** `boolean`

Registers your instance of the Economy interface as the server's economy provider. Returns a boolean based on if the registration failed or succeeded.


***


##### getEconomy()

**Arguments:** `none`

**Return Type:** `Economy`

Returns an instance of the registered economy. Returns null if none could be found.


***


##### economyRegistered()

**Arguments:** `none`

**Return Type:** `boolean`

Returns a boolean based on if there is an economy registered or not.


***