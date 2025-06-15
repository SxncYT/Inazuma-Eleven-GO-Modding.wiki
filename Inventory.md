# ⚡ Inventory
This page shows a summary about code functions related to the inventory.

## RunGetItem
This function gives an item to the player.

### Information
* item_number = the item number (example: "ssa0100")
* item_quantiy = the amount

### Code
```squirrel
RunGetItem([item_number], [item_quantity]);
```

## CMND_ADD_ITEM
This function add an item to the inventory.

### Information
* item_number = the item number (example: "ssa0100")
* item_quantiy = the amount

### Code
```squirrel
CMND_ADD_ITEM([item_number], [item_quantity])
```

## CMND_DEL_ITEM
This function deletes an item in the inventory.

### Information
* item_number = the item number (example: "ssa0100")
* item_quantiy = the amount

### Code
```squirrel
CMND_DEL_ITEM([item_number], [item_quantity])
```