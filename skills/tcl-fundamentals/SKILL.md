---
name: tcl-fundamentals
description: "Use when writing Tcl code, debugging Tcl substitution issues, or encountering unexpected Tcl behavior. Contains the Dodekalogue (12 rules), everything-is-a-string philosophy, quoting rules (braces vs quotes), substitution order, and double substitution dangers. Essential foundation for all Tcl work."
---

# Tcl 8.6 Fundamentals

## The Dodekalogue (12 Rules of Tcl)

These rules define ALL of Tcl's syntax and semantics. There are no exceptions.

### Rule 1: Commands
A script is one or more commands separated by newlines or semicolons. Close bracket `]` terminates command substitution.

### Rule 2: Two-Phase Evaluation
Step 1: Parser breaks command into words, performs substitutions uniformly.
Step 2: First word locates the command, remaining words become arguments. Each command interprets its arguments however it wants.

### Rule 3: Words
Separated by whitespace (spaces, tabs). Newlines are command separators, not word separators.

### Rule 4: Double Quotes
`"..."` groups words. Variable `$`, command `[...]`, and backslash `\` substitutions remain ACTIVE inside.

### Rule 5: Argument Expansion
`{*}` prefix expands a list into separate words. This is the ONLY mechanism that changes word boundaries after parsing.

### Rule 6: Braces
`{...}` groups words with NO substitutions (except backslash-newline). Braces nest.

### Rule 7: Command Substitution
`[script]` evaluates the enclosed script and substitutes the result. Not performed inside braces.

### Rule 8: Variable Substitution
`$name`, `$name(index)`, or `${name}`. Name chars: ASCII letters, digits, underscores, `::`.

### Rule 9: Backslash Substitution
Standard: `\a \b \f \n \r \t \v \\ \ooo \xhh \uhhhh \Uhhhhhhhh`.
Backslash-newline replaces `\` + newline + following whitespace with a single space. This occurs EVEN INSIDE BRACES (the sole exception to Rule 6).

### Rule 10: Comments
`#` starts a comment ONLY where Tcl expects the first word of a command. `puts #this` is NOT a comment.

### Rule 11: Single-Pass Substitution (CRITICAL)
Each character is processed EXACTLY ONCE, left-to-right. Substitution results undergo NO further substitution.
```tcl
set x {[exec rm -rf /]}
puts $x    ;# Outputs the literal string "[exec rm -rf /]" -- safe
```

### Rule 12: Substitution Preserves Word Boundaries
`$var` containing `"a b c"` produces ONE word, not three. Only `{*}$var` expands it to multiple words.

---

## Everything Is a String (EIAS)

Every value in Tcl is a string. There are no types at the language level.

- `"8"` the string and `8` the number are identical
- A procedure decides what a string means: `expr` sees numbers, `lindex` sees lists, `eval` sees scripts
- Serialization is free -- every value already has a string representation
- No operators (they're commands), no keywords (they're commands), no code blocks (they're strings)

**Dual-ported objects (implementation detail):** Internally, values cache both a string and a typed representation (list, int, dict). This is invisible at the script level but matters for performance (see tcl-performance skill).

---

## Quoting Rules

### When to Use Nothing (Bare Words)
Simple values without whitespace or special characters:
```tcl
set greeting Hello
puts stdout
```

### When to Use Braces `{}`
When content should be LITERAL (no substitutions). Used for:
```tcl
# Script bodies
if {$x > 0} { puts yes }

# Expressions (ALWAYS)
expr {$a + $b}

# Lists with whitespace
set colors {red green blue}

# Deferred evaluation
after 1000 {puts done}
```

### When to Use Double Quotes `""`
When you need BOTH substitution AND whitespace:
```tcl
set name Bob
puts "Hello, $name!"
```

### The Critical Distinction
| Quoting | Substitutions | Use Case |
|---------|--------------|----------|
| `{...}` | None (except `\`-newline) | Script bodies, expressions, literal data |
| `"..."` | `$`, `[...]`, `\` all active | Strings needing variable interpolation |
| nothing | `$`, `[...]`, `\` all active | Simple single words |

---

## Double Substitution -- The #1 Danger

Certain commands (`expr`, `if`, `while`, `eval`, `subst`) perform ADDITIONAL substitutions on arguments that were already substituted by the parser.

```tcl
# DANGEROUS -- $x gets substituted by parser, then expr evaluates the result
set x {[exec format C:\]}
set y [expr $x + 3]       ;# Would execute the command!

# SAFE -- braces prevent parser substitution, expr handles $x itself
set y [expr {$x + 3}]     ;# Error: not a number, but safe
```

**The rule:** ALWAYS brace `expr`, `if` test, `while` test, and `for` test arguments.

```tcl
# BAD
if $condition { ... }
while "$running" { ... }
for {set i 0} {$i < $n} {incr i} { ... }  ;# This one IS correct

# GOOD
if {$condition} { ... }
while {$running} { ... }
```

---

## Use `--` for Defensive Programming

When a command takes option flags, use `--` before data arguments to prevent data from being misinterpreted as flags:

```tcl
# If $variable is "-glob", switch interprets it as a flag
switch -- $variable { ... }

# If pattern starts with -, regexp thinks it's a flag
regexp -- {-[a-z]+} $string

# Safe unset when variable name might start with -
unset -- $varname
```

Not all commands support `--`. Check the docs. Key commands that do: `switch`, `regexp`, `regsub`, `unset`, `glob`, `lsearch`.

---

## Safe Command Construction with `list`

`list` is the ONLY safe way to build commands from untrusted data:

```tcl
# DANGEROUS -- injection risk
eval "set var $value"

# SAFE -- list handles all escaping
eval [list set var $value]

# MODERN (8.5+) -- use {*} expansion instead of eval
set var $value   ;# direct is best when possible
```

**Key principle:** Ensure all arguments to `eval` are pure lists. String concatenation for command building is NEVER safe.

---

## Common Traps

### Opening Brace Must Be on Same Line
```tcl
# WRONG -- parser sees "if {expr}" as complete command, then "{" starts new command
if {$x > 0}
{
    puts yes
}

# RIGHT
if {$x > 0} {
    puts yes
}
```

### Comments Between switch Arms
```tcl
# WRONG -- comments between pattern/body pairs break switch
switch -- $x {
    # Handle the foo case     ;# THIS IS A PATTERN, not a comment!
    foo { puts foo }
}

# RIGHT -- put comments inside the body or on pattern line
switch -- $x {
    foo {  ;# Handle the foo case
        puts foo
    }
}
```

### `string is` Empty String Trap
```tcl
string is integer ""     ;# Returns 1! Empty string "is" any type
string is integer -strict ""  ;# Returns 0 -- use -strict
```

### Variable Indirection
```tcl
set varname "x"
set $varname 42    ;# Sets variable "x" to 42, NOT "varname"
set x 42           ;# This is what you probably meant
```
