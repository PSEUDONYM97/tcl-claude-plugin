---
name: tcl-performance
description: "Use when optimizing Tcl code, diagnosing slow Tcl scripts, or encountering shimmering. Contains patterns for bytecode compilation, bracing expressions, avoiding shimmering, efficient string/list building, eval alternatives, and benchmarking. Covers the 6-17x performance impact of unbraced expressions."
---

# Tcl 8.6 Performance Optimization

## Rule #1: ALWAYS Brace Expressions

This single change gives 6-17x speedup. Applies to `expr`, `if`, `while`, `for` test.

```tcl
# SLOW (6-17x slower) -- regenerates expression object every call
set a [expr $b + $c]
if "$x > 0" { ... }

# FAST -- bytecode compiled, cached
set a [expr {$b + $c}]
if {$x > 0} { ... }
```

**Why:** Braced expressions are a single Tcl_Obj that caches the compiled bytecode. Unbraced expressions concatenate multiple arguments into a temporary string, re-parse every time, and cannot be byte-compiled.

**The only exceptions** (rare):
```tcl
# Operator in a variable (Tcl-unique capability)
set op +; expr $x $op $y

# Expression built dynamically
expr [join $intlist +]

# Better alternative (8.5+): math operators as commands
::tcl::mathop::+ {*}$intlist
```

---

## Rule #2: Put Code in Procedures

Global-level code gets minimal optimization. Procedures get full bytecode compilation.

```tcl
# SLOW -- interpreted at global level
for {set i 0} {$i < 100000} {incr i} {
    expr {$i + 77}
}

# FAST -- bytecoded inside a proc
proc main {} {
    for {set i 0} {$i < 100000} {incr i} {
        expr {$i + 77}
    }
}
main
```

---

## Shimmering -- The Silent Performance Killer

Every Tcl value internally caches both a string representation and a typed representation (list, int, dict, etc.). When you use a value as a different type, the old representation is discarded and rebuilt. Repeated back-and-forth = shimmering.

### BAD: Alternating types
```tcl
# Every iteration: lappend needs list rep, append needs string rep
for {set i 0} {$i < 10000} {incr i} {
    lappend x $i     ;# Builds list internal rep
    append x .        ;# Discards list rep, builds string rep
}
```

### GOOD: Consistent type usage
```tcl
for {set i 0} {$i < 10000} {incr i} {
    lappend x $i     ;# Stays as list the whole time
}
```

### Detection
```tcl
# 8.6+ (unsupported but useful for debugging)
tcl::unsupported::representation $value
```

### Rules to Avoid Shimmering
- Don't mix `string` operations and `list` operations on the same variable
- Use `llength $list` not `string length $list` to check list size
- Use `string equal $s ""` not `llength $s` to check string emptiness
- Keep numeric variables numeric: use `incr`, not `set x [expr {$x + 1}]`

---

## Efficient String Building

```tcl
# SLOW -- copies entire string on every iteration
for {set i 0} {$i < 10000} {incr i} {
    set result "$result $i"    ;# Full copy each time!
}

# FAST -- append modifies in-place when it has sole ownership
set result ""
for {set i 0} {$i < 10000} {incr i} {
    append result " " $i       ;# O(1) amortized
}
```

`append` and `lappend` can extend storage in-place without copying. `set a $a$b` always copies.

---

## Efficient List Building

```tcl
# SLOW
set result {}
for {set i 0} {$i < 10000} {incr i} {
    set result [linsert $result end $i]    ;# Returns new list each time
}

# FAST
set result {}
for {set i 0} {$i < 10000} {incr i} {
    lappend result $i    ;# In-place when possible
}
```

---

## Use foreach, Not Indexed Loops

```tcl
# SLOW -- llength + lindex each iteration
for {set i 0} {$i < [llength $list]} {incr i} {
    set item [lindex $list $i]
}

# FAST -- bytecoded iteration, no index overhead
foreach item $list {
    # ...
}
```

---

## Use `{*}` Instead of eval

```tcl
# SLOW -- eval is NOT bytecoded, 4-20x slower
eval exec grep foo $filelist

# FAST -- {*} is bytecoded (8.5+)
exec grep foo {*}$filelist

# SLOW
eval [list entry $path] $args

# FAST
entry $path {*}$args
```

`eval` forces string representation of ALL arguments even if only one isn't a pure list. Use `{*}` expansion for argument unpacking.

---

## Regular Expression Performance

- Constant patterns are compiled once and cached automatically
- Variable patterns recompile each time -- cache in a variable if reused
- Minimize backtracking: use non-greedy quantifiers or anchors
- `regexp -all` is faster than looping with `-start`

---

## The env Array is Slow

Every access to `$env(...)` synchronizes with the C environment via system calls.

```tcl
# SLOW in a loop
foreach item $list {
    if {$env(DEBUG)} { puts $item }
}

# FAST -- cache locally
set debug $env(DEBUG)
foreach item $list {
    if {$debug} { puts $item }
}
```

---

## Binary Search for Sorted Lists

```tcl
# SLOW -- O(n) linear scan
lsearch -exact $sortedList $value

# FAST -- O(log n) binary search
lsearch -sorted -exact $sortedList $value
```

---

## Batch Database/File Operations

```tcl
# SLOW -- open/close per item
foreach item $items {
    set f [open $file a]
    puts $f $item
    close $f
}

# FAST -- open once
set f [open $file a]
foreach item $items {
    puts $f $item
}
close $f
```

---

## Use `string equal` for Comparisons

```tcl
# OK but slower
if {[string compare $a $b] == 0} { ... }

# FAST (8.4+)
if {$a eq $b} { ... }

# Also fast
if {[string equal $a $b]} { ... }
```

Use `eq`/`ne` in expressions for string comparison. Use `==`/`!=` only for numeric comparison.

---

## upvar to Avoid Indirection

```tcl
# SLOW -- repeated array indirection
proc process {arrayName} {
    upvar 1 $arrayName arr
    # arr(key) is now a direct reference, not resolved through arrayName each time
}
```

---

## Quick Reference: Performance Impact

| Pattern | Speedup |
|---------|---------|
| Brace expressions | 6-17x |
| Code in procs vs global | 2-5x |
| `{*}` vs eval | 4-20x |
| `foreach` vs indexed for | 2-3x |
| `lappend` vs set+concat | 5-50x (scales with size) |
| `append` vs set+concat | 5-50x (scales with size) |
| `-sorted` lsearch | O(log n) vs O(n) |
| Cache env vars | 10-100x in loops |
