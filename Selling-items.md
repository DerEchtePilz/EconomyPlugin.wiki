Selling items is very easy and is done via a command!

`/createoffer` is the command you need! It takes three additional arguments:
- an item id. This can be `minecraft:cobblestone` or `minecraft:netherite_sword`. The important thing is that you have to have this item in your inventory!
- the amount of items you want to sell. This is not freely choosable, it is defined by a config value. By default, you can sell 1 to 10 items but people with the permission `modify_config` are able to change that value. It also is very important to have this amount in your inventory.
- the item price. This also is defined by a config value. By default, you can sell items for a price between 50 and 5000 coins but again people with the permission `modify_config` are able to change that.

So, in general, setting up an offer could look something like this:

`/createoffer minecraft:cobblestone 1 500`

This would create an offer for one cobblestone at the cost of 500 coins!

You also need a permission for this: create_offer

[Home](https://github.com/DerEchtePilz/EconomyPlugin/wiki) [Buying items](https://github.com/DerEchtePilz/EconomyPlugin/wiki/Buying-items)