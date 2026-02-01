# Utilities: Spatial Math
Tiny DataLib includes pre-optimized functions for world-space calculations.

### 1. Distance Calculation
Calculates the Euclidean distance between two entities via their UUIDs.

**Usage:**
1. Put the first UUID in `tiny_datalib:temp distance.UUID1`
2. Put the second UUID in `tiny_datalib:temp distance.UUID2`
3. Call: `function tiny_datalib:calc/distance with storage tiny_datalib:temp distance`

*The result is returned by the function (execute store result to get the value).*

### 2. Raycast Block
Detects the block an entity is looking at. 
* **Range:** Any.
* **Usage:** `function tiny_datalib:raycast/block {range:<range>,notfound:<notfound>}`
* **<range>:** Maximum Range
* **<notfound>:** Return value if no block wasn't found

*The result is returned by the function again (execute store result to get the value).*

---