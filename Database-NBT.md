# Database: Raw NBT Data
If you need to store more than just numbers (like items, arrays, or nested objects), use the Data functions.

### 1. Partial Data (Path Specific)
* **Set:** `function tiny_datalib:database/data/set {with:"entity @s", data:"Inventory"}`
  *Takes data from storage `tiny_datalib:database save`.*
* **Get:** `function tiny_datalib:database/data/get {with:"entity @s", data:"Inventory"}`
  *Outputs to storage `tiny_datalib:database output`.*

### 2. Full Entry Management
* **Set Full:** `function tiny_datalib:database/data/set_full with entity @s`
  *Replaces the entire NBT object for that entry.*
* **Get Full:** `function tiny_datalib:database/data/get_full with entity @s`
  *Retrieves all data for that entry into storage.*

### Return Codes
* `-1`: Entry not found.
* `-2`: Specific NBT path (data) not found.

---