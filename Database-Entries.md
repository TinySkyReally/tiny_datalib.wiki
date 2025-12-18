# Database: Entry Management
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