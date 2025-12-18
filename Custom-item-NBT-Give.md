# Custom Give System
The Custom Give system allows you to give items to players using data from blocks (like chests) or other entity NBT.

### 1. Standard Give (No Macro)
Requires the item data to be in `storage tiny_datalib:temp item`.
```mcfunction
# Example: Copy item from a chest to player
data modify storage tiny_datalib:temp item set from block ~ ~ ~ Items[0]
function tiny_datalib:give/item
```

### 2. Macro Give (Simplified)
```mcfunction
# Example: Give player their own selected item (useful for cloning)
function tiny_datalib:give/item/macro {with:"entity @s", data:"SelectedItem"}
```

### Return Codes

* `1`: Success.
* `-1`: Invalid Item ID.
* `-2`: Invalid Item Count.
* `-3`: Execution context is not a player.

---