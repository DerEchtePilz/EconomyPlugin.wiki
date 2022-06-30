## Selling items to other players
Command: /createoffer

**Usage:** `/createoffer` `<item>` `<amount>` `<price>`
- `<item>` => This should contain a Minecraft itemstack. This could look somewhat like this: `minecraft:cobblestone`
- `<amount>` => This is the amount of items you want to sell. This is limited and managed by a config value.
- `<price>` => This is the price you want to sell your items for. This also is limited and managed by a config value.

### Permission
This command requires the permission `create_offer`

## Cancelling offers
Command /canceloffer

Usage: `/canceloffer`

This opens a menu where you can view all your offers! You can cancel them by just clicking on them.

### Permission
This command requires the permission `cancel_offer`

## Buying items from other players
Command /buy

Usage: /buy `[<item>|<query>]`
- `/buy` => Opens the buy menu with all items
- `/buy`
  - `<item>` => Requires a Minecraft itemstack like `minecraft:cobblestone`. This opens the buy menu with only items of the specified type
  - `<query>` => Accepts arguments `player`, `special`. Depending on what you you type, the buy menu is opened with only player offers or only with special offers

### How to view the price?
Items themselves do not display the price and seller.

However, you can view item prices by right-clicking an offer. This will send a message containing seller, price and amount!

### Permission
This command requires the permission `buy_offer`