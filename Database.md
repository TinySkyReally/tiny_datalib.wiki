## Database: Entry Management
The Database system allows you to store custom data attached to a specific key. By default, it uses Player/Entity UUIDs, but v0.0.2 introduced **Custom Keys** for global storage.

### 1. Adding an Entry
An entry must be "registered" before you can write data to it.

* **UUID Entry (Standard):**
  `function tiny_datalib:database/entry/add with entity @s`
  *Automatically uses the executor's UUID.*

* **Custom Entry (Macro):**
  `function tiny_datalib:database/entry/add/macro {ENTRY:"MyKeyName"}`
  *Uses a custom string or NBT value as the unique key.*

### 2. Removing an Entry
* **UUID Entry:** `function tiny_datalib:database/entry/remove with entity @s`
* **Custom Entry:** `function tiny_datalib:database/entry/remove/macro {ENTRY:"MyKeyName"}`

### Return Codes
* `1`: Successful.
* `-1`: Entry already exists (when adding) or Entry does not exist (when removing).

---

## Database: Raw NBT Data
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

## Database: Variables & Math
Variables are stored as **Integers** within an entry. This is the most efficient way to track levels, mana, coins, or kill counts.

### 1. Setting and Getting
* **Set Var:** `function tiny_datalib:database/var/set {with:"entity @s", var:"MyVar", value:100}`
* **Get Var:** `function tiny_datalib:database/var/get {with:"entity @s", var:"MyVar", none:0}`
  *The value is returned to the function (Use execute store result to get the value).*

### 2. Direct Math Operations
One of the most powerful features of Tiny DataLib is performing math directly on the stored data without needing to move it to a scoreboard first.

**Syntax:**
`function tiny_datalib:database/var/math {with:"entity @s", var:"MyVar", math:"+=", mathvalue:5}`

**Supported Operators:**
* `+=` (Addition)
* `-=` (Subtraction)
* `*=` (Multiplication)
* `/=` (Division)
* `%=` (Modulus)
* `=`  (Set)
* `<`  (Minimum)
* `>`  (Maximum)
* `><` (Swap)

---