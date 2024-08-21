# Control Codes
It seems only `00`, `01`, `02`, `03`, `04`, `05`, `20`, `21`, `22` and `23` (all hex) are valid control codes. From Catador:

* 00 "eob"
* 01 "newline"
* 02 I have labeled this "next_text" because in the text dump it just seemed to fallthrough into the next text ID
* 03 "next"
* 04 "goto(address)"
* 05 "nop"
* 20 "set_pos(x, y)"
* 21 "print_string(address)"
* 22 "repeat(tile, count)"
* 23 "print_number(address, bytelength)"

a few example usages of `23` are
* `23 12 74 03 00` prints current ATM balance (located at $7412, 3 bytes long)
* `23 15 74 03 00` prints money earned since last call (located at $7415, 3 bytes long)
* `23 2A 00 02 00` prints price of an item (located at $002A, 2 bytes long)

# Item Names
all the item names are just one big block at the very beginning of the rom. The maximum length for an item name is 11 characters.