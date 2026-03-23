---
name: tcl-collections
description: "Use when working with Tcl lists, dicts, or arrays. Contains patterns for list operations (lmap, lsearch, lsort, lassign), dict operations (dict get/set/for/map/filter/with), array patterns, the list-vs-concat distinction, split gotchas, and shimmering warnings. Covers Tcl 8.6 features like lmap."
---

# Tcl 8.6 Collections (Lists, Dicts, Arrays)

## Lists

### Creating Lists
```tcl
list a b "c d"              ;# {a b {c d}} -- 3 elements, properly quoted
set colors {red green blue}  ;# Literal list

# DANGER: concat flattens one level
concat {a b} {c d}          ;# {a b c d} -- 4 elements!
list {a b} {c d}            ;# {{a b} {c d}} -- 2 elements
```

### Accessing
```tcl
lindex $list 0              ;# First element
lindex $list end            ;# Last element
lindex $list end-1          ;# Second to last
lindex $list 1 2 3          ;# Nested: $list[1][2][3]
lrange $list 1 3            ;# Elements 1 through 3 (inclusive)
llength $list               ;# Element count
```

**Gotcha:** `lindex` returns empty string for out-of-range (no error). `lset` throws an error for out-of-range.

**Gotcha:** `lrange $list $i $i` is NOT the same as `lindex $list $i`. `lrange` preserves list quoting: `lrange {a {b c} d} 1 1` returns `{{b c}}`, `lindex` returns `{b c}`.

### Modifying (In-Place)
```tcl
lappend listVar elem1 elem2     ;# Append elements (fast, in-place)
lset listVar $idx $newValue     ;# Replace element at index
lset listVar 1 2 $val          ;# Nested: set $list[1][2]
```

### Modifying (Returns New List)
```tcl
linsert $list $idx elem1 elem2  ;# Insert before index
lreplace $list $first $last     ;# Delete range
lreplace $list $first $last $new ;# Replace range
lreverse $list                   ;# Reverse order
```

### Destructuring
```tcl
lassign $list a b c             ;# a=first, b=second, c=third
# Extra vars get empty string. Returns unassigned remainder.
set rest [lassign $list first second]

# Swap trick
lassign [list $b $a] a b
```

### Searching
```tcl
lsearch -exact $list $value          ;# Index of exact match (-1 if none)
lsearch -glob $list "foo*"          ;# Glob pattern
lsearch -regexp $list {^\d+$}       ;# Regex

# Return values instead of indices
lsearch -all -inline -exact $list $val

# Filter: all except matches
lsearch -all -inline -not -exact $list "remove_me"

# Binary search on sorted list (O(log n) vs O(n))
lsearch -sorted -exact $sortedList $value

# Search nested lists by sub-element
lsearch -index 1 -all -inline $records "pattern"
```

### Sorting
```tcl
lsort $list                          ;# ASCII sort (default)
lsort -dictionary $list              ;# Case-insensitive, numbers sort numerically
lsort -integer $list                 ;# Numeric sort
lsort -unique $list                  ;# Remove duplicates
lsort -decreasing $list              ;# Reverse order

# Sort by field in nested lists
lsort -index 1 -integer $records     ;# Sort by second sub-element

# Sort dict-like list by stride
lsort -stride 2 $flatDict           ;# Sort key-value pairs by key
lsort -stride 2 -index 1 $flatDict  ;# Sort by value
```

### Mapping and Filtering (8.6)
```tcl
# Transform every element
lmap x $list { string toupper $x }

# Filter: use continue to skip
lmap x $values { expr {$x > 0 ? $x : [continue]} }

# Zip two lists
lmap a $list1 b $list2 { list $a $b }
```

### Conversion
```tcl
join $list ", "              ;# List to string with separator
split $string ":"            ;# String to list on delimiter
split $string {}             ;# Split into individual characters
```

**`split` gotchas:**
- Splits on EACH CHARACTER in the delimiter set, not the string: `split "abc" "ab"` splits on "a" OR "b"
- Adjacent delimiters produce empty elements: `split "a::b" ":"` returns `{a {} b}`
- Leading/trailing delimiters produce empty elements: `split ":a:" ":"` returns `{{} a {}}`

---

## Dicts

Dicts are order-preserving key-value mappings. String representation is an even-element list.

### Creating and Accessing
```tcl
dict create name "John" age 42
set d {name John age 42}        ;# Same thing

dict get $d name                 ;# "John" -- ERROR if key missing!
dict exists $d name              ;# 1 (boolean check first)
dict size $d                     ;# 2
dict keys $d                     ;# {name age}
dict values $d                   ;# {John 42}
```

**CRITICAL:** `dict get` throws an error if the key doesn't exist. ALWAYS guard:
```tcl
if {[dict exists $d key]} {
    set val [dict get $d key]
}
```

### Modifying (In-Place on Variable)
```tcl
dict set d name "Jane"           ;# Update/add key
dict unset d age                 ;# Remove key
dict incr d count                ;# Increment (default +1, creates if missing)
dict append d notes " more text" ;# Append to value string
dict lappend d tags "new"        ;# Append to value as list
```

### Modifying (Returns New Dict Value)
```tcl
dict merge $defaults $overrides  ;# Last dict wins for dupes
dict remove $d key1 key2        ;# Remove keys (safe if missing)
dict replace $d key1 val1       ;# Update/add pairs
```

### Nested Dicts
```tcl
# Multi-key paths navigate nested dicts
dict set employees $id name "John"
dict set employees $id age 30
dict get $employees $id name     ;# "John"
dict exists $employees $id name  ;# 1
```

### Iteration
```tcl
# Iterate in insertion order
dict for {key value} $d {
    puts "$key = $value"
}

# Transform values (returns new dict)
dict map {k v} $d {
    string toupper $v
}

# Filter by key pattern
dict filter $d key "user_*"

# Filter by value pattern
dict filter $d value "active"

# Filter by script
dict filter $d script {k v} {
    expr {$v > 0}
}
```

### Scope-Based Access
```tcl
# Bind specific keys to local vars, write back after body
dict update d name n age a {
    set n "JANE"
    incr a
}

# Bind ALL keys to same-named local vars
dict with d {
    puts "$name is $age"
    set age 43
}
```

**WARNING:** `dict with` is dangerous -- if a dict key has the same name as the dict variable, the variable gets overwritten. Use in procs to limit scope.

### Common Dict Patterns
```tcl
# Word frequency counter
foreach word $words {
    dict incr counts $word
}

# Default value
if {![dict exists $d key]} {
    dict set d key "default"
}

# Merge with defaults (user overrides defaults)
set config [dict merge $defaults $userConfig]
```

---

## Arrays

Arrays are NOT values -- they're collections of variables that share a name. Cannot be passed by value, only by name.

```tcl
array set opts {-color red -size 10}
set opts(-color)                 ;# "red"
array get opts                   ;# Flat key-value list (unordered!)
array names opts                 ;# List of keys
array size opts                  ;# Number of elements
array exists opts                ;# 1 if array
info exists opts(-color)         ;# 1 if element exists

# Pass by reference
proc configure {arrayName} {
    upvar 1 $arrayName opts
    set opts(-color) blue
}
```

**Arrays vs Dicts:**

| Feature | Array | Dict |
|---------|-------|------|
| Is a value | No (collection of variables) | Yes (single value) |
| Pass to proc | By name with `upvar` | By value |
| Order | Unordered | Insertion order preserved |
| Trace individual keys | Yes | No |
| Nested access | Manual | `dict get $d k1 k2` |
| Performance | Hash table | Hash table |
| Return from proc | `array get` (lossy) | Direct return |

**Rule of thumb:** Prefer dicts for data structures. Use arrays when you need variable traces on individual keys or compatibility with older code.

---

## Key Distinctions

### list vs concat
```tcl
list a b "c d"    ;# {a b {c d}} -- preserves grouping
concat a b "c d"  ;# {a b c d}   -- flattens one level
```

### lappend vs linsert
```tcl
lappend var elem  ;# Modifies variable in-place (fast)
linsert $list end elem  ;# Returns new list (slow for variables)
```

### In-Place vs Value Operations

| Modifies variable | Returns new value |
|---|---|
| `lappend`, `lset` | `linsert`, `lreplace`, `lsort`, `lmap`, `lreverse` |
| `dict set`, `dict unset`, `dict incr`, `dict append`, `dict lappend`, `dict update`, `dict with` | `dict get`, `dict merge`, `dict remove`, `dict replace`, `dict filter`, `dict map`, `dict keys`, `dict values` |

---

## The K Combinator (Copy-Free Modification)

```tcl
# Avoid full list copy on modification
set list [lreplace $list[set list {}] $idx $idx $newVal]
```

The `$list[set list {}]` trick: reads the value, then clears the variable. Since the variable no longer holds a reference, `lreplace` can modify in-place instead of copying. Useful in tight loops on large lists.
