---
name: tcl-strings-and-regex
description: "Use when doing Tcl string manipulation, pattern matching, text parsing, format/scan, regexp/regsub, or encoding conversion. Contains string subcommand patterns, regex idioms with Tcl-specific syntax (\\m \\M word boundaries), format/scan gotchas, and common pitfalls like string-is empty trap and string-trim per-character behavior."
---

# Tcl 8.6 Strings and Regular Expressions

## String Subcommands -- Key Patterns and Gotchas

### Comparison
```tcl
string equal $a $b                      ;# Boolean: 1 if identical
string equal -nocase $a $b             ;# Case-insensitive
string compare $a $b                    ;# Returns -1, 0, or 1

# In expressions, use eq/ne (faster, no numeric coercion)
if {$a eq $b} { ... }
```

### Search and Extract
```tcl
string first $needle $haystack          ;# First occurrence index, -1 if not found
string last $needle $haystack           ;# Last occurrence
string index $str $i                    ;# Single character (empty if out of range)
string range $str $first $last          ;# Substring, inclusive both ends
string length $str                      ;# Character count (not bytes)
```

### Transform
```tcl
string tolower $str                     ;# Lowercase
string toupper $str                     ;# Uppercase
string totitle $str                     ;# First char upper, rest lower
string reverse $str                     ;# Reverse
string repeat $str $n                   ;# Repeat N times
string replace $str $first $last ?new?  ;# Replace character range
```

### Map (Bulk Substitution)
```tcl
# Ordered key-value replacement, single-pass
string map {& &amp; < &lt; > &gt;} $html

# Case-insensitive
string map -nocase {foo bar baz qux} $text
```
**Gotcha:** Earlier keys take priority in overlapping prefixes. `{abc 1 ab 2 a 3}` checks "abc" first.

### Trim
```tcl
string trim $str                        ;# Remove leading+trailing whitespace
string trim $str "abc"                  ;# Remove any of chars a, b, c
string trimleft $str
string trimright $str
```
**Gotcha:** `string trim` removes INDIVIDUAL CHARACTERS from the set, not the string as a whole. `string trim "abcba" "ab"` returns `"c"`.

### Type Checking with `string is`
```tcl
string is integer $val                  ;# True if valid integer
string is double $val                   ;# True if valid floating point
string is list $val                     ;# True if valid list
string is alpha $val                    ;# True if all alphabetic
```
**CRITICAL GOTCHA:** `string is` returns 1 for empty strings unless `-strict` is used:
```tcl
string is integer ""           ;# Returns 1! Empty "is" any type
string is integer -strict ""   ;# Returns 0 -- always use -strict for validation
```

Other classes: `alnum`, `ascii`, `boolean`, `control`, `digit`, `entier` (arbitrary-precision int), `false`, `graph`, `lower`, `print`, `punct`, `space`, `true`, `upper`, `wideinteger`, `wordchar`, `xdigit`.

### Glob-Style Matching
```tcl
string match "*.tcl" $filename          ;# * ? [chars] \x
string match -nocase "hello*" $greeting
```

### String Concatenation
```tcl
# For building strings from parts:
string cat $a $b $c                     ;# 8.6.2+, most efficient
append var $a $b $c                     ;# Modifies variable in-place, very fast

# NOT this (full copy each time):
set var "$var$newpart"
```

---

## Index Expressions

Uniform across all string and list commands:

| Expression | Meaning |
|-----------|---------|
| `0`, `1`, `N` | Absolute position |
| `end` | Last element |
| `end-N` | N from end |
| `end+N` | Past end (useful for insert) |
| `M+N` | Arithmetic on indices |
| `M-N` | Arithmetic on indices |

---

## format (sprintf-style)

```tcl
format "Name: %-20s Age: %3d" $name $age
format "%08x" $number           ;# Zero-padded hex
format "%+.2f" $float           ;# Signed, 2 decimal places
format "%c" 65                  ;# Returns "A" (int to char)
```

**Key types:** `%d` (int), `%f` (fixed float), `%e` (scientific), `%g` (auto), `%s` (string), `%x` (hex), `%o` (octal), `%b` (binary, Tcl-specific), `%c` (int to char), `%%` (literal %).

**Positional specifiers (XPG3):** `%2$d` uses 2nd arg. If any is positional, ALL must be.

**Gotcha:** `%c` takes an INTEGER and returns the character. It does not extract a character from a string.

---

## scan (sscanf-style)

```tcl
# With variables -- returns count of successful conversions
scan "John 42" "%s %d" name age

# Inline mode -- returns list (no variables)
set parts [scan "12:34:56" "%d:%d:%d"]   ;# {12 34 56}
```

**CRITICAL GOTCHA:** Use `%d` not `%i` when parsing things like hours/months. `%i` auto-detects base, so "08" fails as invalid octal. `%d` always parses as decimal.

```tcl
scan "08" %i    ;# ERROR -- 8 is not valid octal
scan "08" %d    ;# Returns 8
```

**Other gotchas:**
- `%c` does NOT skip leading whitespace (unlike most conversions)
- `*` in conversion discards the match: `scan "foo 42" "%*s %d"` gets just the number

---

## regexp

```tcl
# Basic match (returns 1/0)
regexp {pattern} $string

# Capture groups
regexp {^(\w+)\s+(\d+)$} $string -> name age

# The -> convention: full match goes to a throwaway variable named ->
regexp {(\d+)-(\d+)} "range 10-20" -> start end
```

### Key Switches
| Switch | Purpose |
|--------|---------|
| `-nocase` | Case-insensitive |
| `-all` | Find all matches, return count |
| `-inline` | Return matches as list (no variables needed) |
| `-indices` | Return start/end pairs instead of text |
| `-start N` | Begin at offset |
| `-line` | `.` and `[^` don't match newline; `^`/`$` match line boundaries |
| `--` | End of switches (ALWAYS use before pattern) |

### Tcl-Specific Regex Features
- `\m` and `\M` for word boundaries (NOT `\b`/`\B`)
- `\y` matches any word boundary
- `\A` and `\Z` for string start/end (different from `^`/`$` with `-start`)

### Common Patterns
```tcl
# Extract all words
regexp -all -inline {\S+} $string

# Count occurrences
set count [regexp -all {pattern} $string]

# Extract all capture groups (flat list!)
regexp -all -inline {(\w+)=(\w+)} "a=1 b=2"
# Returns: {a=1 a 1 b=2 b 2}  -- full+groups for EACH match, flattened

# Discard full match, keep captures
regexp {^(\d+)/(\d+)/(\d+)$} $date -> month day year
```

**Gotcha:** `-all -inline` with groups returns a FLAT list: full match + groups repeated for each match. Not nested.

**Always use `--` before the pattern:**
```tcl
regexp -- {-\w+} $str    ;# Without --, pattern "-\w+" looks like a flag
```

---

## regsub

```tcl
# Modern form (no variable -- returns result directly)
set result [regsub {pattern} $string {replacement}]

# Replace all
set result [regsub -all {\d+} $string {NUM}]

# With backreferences
set result [regsub {(\w+)\s+(\w+)} $string {\2 \1}]
```

**SubSpec:** `&` or `\0` = full match. `\1`-`\9` = capture groups. `\\` = literal backslash.

**ALWAYS brace the subSpec** to prevent Tcl parser backslash conflicts:
```tcl
# WRONG -- Tcl parser eats backslashes before regsub sees them
regsub {(\w+)} $s "\1"

# RIGHT -- braces protect backslashes for regsub
regsub {(\w+)} $s {\1}
```

---

## encoding

```tcl
encoding convertfrom utf-8 $bytes      ;# External bytes to Tcl string
encoding convertto utf-8 $string       ;# Tcl string to external bytes
encoding system                         ;# Current system encoding
encoding names                          ;# List all available encodings
```

Tcl strings are internally Unicode. External data (files, sockets) must be converted explicitly. Set channel encoding with `chan configure $ch -encoding utf-8`.

---

## binary (Binary Data)

```tcl
# Encode/decode
binary encode base64 $data
binary decode hex $hexstring

# Pack/unpack structured data
binary format "i2s" $int1 $int2 $short    ;# Pack
binary scan $data "i2s" int1 int2 short   ;# Unpack
```

**Key format chars:** `a`/`A` (byte string), `c` (8-bit int), `s`/`S` (16-bit LE/BE), `i`/`I` (32-bit LE/BE), `w`/`W` (64-bit LE/BE), `f`/`d` (float/double native), `n` (32-bit network/BE), `x` (null pad).

Use explicit endian variants (`n`, `S`, `I`, `W`) for network/cross-platform code.

---

## Quick Reference: String Operations

| Need | Command |
|------|---------|
| Check equality | `$a eq $b` or `string equal $a $b` |
| Case-insensitive equal | `string equal -nocase $a $b` |
| Contains substring | `string first $needle $hay` >= 0 |
| Starts with prefix | `string equal -length [string length $pfx] $pfx $str` |
| Bulk replace | `string map {old new old2 new2} $str` |
| Validate type | `string is integer -strict $val` |
| Split to chars | `split $str {}` |
| Join list | `join $list ", "` |
| Extract all matches | `regexp -all -inline {pattern} $str` |
| Substitute first | `regsub {pat} $str {rep}` |
| Substitute all | `regsub -all {pat} $str {rep}` |
