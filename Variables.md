minicalc lets you store, save, and load a set of variables for commonly used numbers. 

# operands
The equation has both a left and right operand. the left operand is always present, while the right operand is not. when there is no right operand, only commands that operate on the left operand will do anything.

# variable files
minicalc can save and load your variables to and from a file to persist between sessions. by default minicalc loads variables from `minicalc-vars` when it is opened, however you can change this with the `--vars` option to use whatever file you want.

here's some relevant commands for variable files:
# `p <x1>`
### aliases
- `path <x1>`
## description
sets `<x1>` as the path that is read from and written to when running `w` or `r` with no arguments.
# `r <x1>`
### aliases
- `read <x1>`
## description
sets the variables file path to `<x1>` and then reads from it.
# `w <x1>`
### aliases
- `write <x1>`
## description
sets the variables file path to `<x1>` and then writes to it.

# storing and loading
variables can be assigned to of from either operand of the equation, and you can even store the result of the equation in a variable.

here are the relevant commands:
# `s <source> <name>`
### aliases
- `st <source> <name>`
- `store <source> <name>`
## description
stores the value in `<source>` in a variable named `<name>`.
`<source>` can be any of the following:
- `l` or `left` for the left operand
- `r` or `right` for the right operand
- `R` or `result` for the result of the equation
# `l <dest> <name>`
### aliases
- `ld <dest> <name>`
- `load <dest> <name>`
## description
loads the variable named `<name>` and puts it in `<dest>`.
`<dest>` can be any of the following:
- `l` or `left` for the left operand
- `r` or `right` for the right operand