# Database: Variables & Math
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