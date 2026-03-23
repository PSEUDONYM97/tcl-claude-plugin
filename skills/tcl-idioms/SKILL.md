---
name: tcl-idioms
description: "Use when writing idiomatic Tcl, structuring Tcl procedures, or applying Tcl style conventions. Contains patterns for upvar/uplevel, custom control structures, argument parsing, namespace ensembles, naming conventions, formatting rules, safe command construction, and the Tcl style guide. Covers callback patterns and defensive programming."
---

# Tcl 8.6 Idioms and Style

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Exported/public | Lowercase start | `addWindow`, `processData` |
| Private/internal | Uppercase start | `HelperProc`, `ValidateInput` |
| Multi-word | camelCase | `parseArguments` |
| Variable -> variable | Suffix `Name` | `arrayName`, `varName` |
| Variable -> script | Suffix `Script` | `callbackScript` |
| Variable -> partial cmd | Suffix `Cmd` | `scrollCmd` |

---

## Formatting Rules

```tcl
# 4 spaces per indent (not tabs)
# Opening brace on same line (REQUIRED by parser)
# Always use braces even for single-statement bodies
# One command per line
# Explicit return always

if {($x > 22) && ($y <= 47)} {
    return [expr {$x + $y}]
} elseif {$x == 0} {
    return 0
} else {
    return -1
}

# switch: always use --, put comments on pattern line
switch -exact -- $action {
    start {   ;# Begin processing
        startEngine
    }
    stop {    ;# Halt processing
        stopEngine
    }
    default {
        error "Unknown action: $action"
    }
}

# Never use "then" in if
# Always use "else" and "elseif"
# Parenthesize sub-expressions in conditions
# End void procs with bare "return"
```

### Comments
```tcl
# Comments on their own line, above the code they describe
# Blank line above comment block (optional at block start)

# Calculate the offset based on window size
set offset [expr {$width / 2}]

# NOT: set offset [expr {$width / 2}]  ;# calculate offset
```

---

## upvar -- Pass by Reference

```tcl
proc modify {varName} {
    upvar 1 $varName var
    set var "modified"
}

set x "original"
modify x          ;# Note: pass the NAME, not the value
puts $x           ;# "modified"
```

**Always specify the level explicitly:** `upvar 1 $varName local`

If the variable name starts with a digit or `#`, it can be misinterpreted as a level argument without the explicit `1`.

### Array Pass-by-Reference
```tcl
proc readConfig {arrayName} {
    upvar 1 $arrayName config
    set config(host) "localhost"
    set config(port) 8080
}

readConfig myConfig
puts $myConfig(host)
```

---

## uplevel -- Custom Control Structures

```tcl
proc repeat {n body} {
    for {set i 0} {$i < $n} {incr i} {
        uplevel 1 $body
    }
}

repeat 3 {
    puts "hello"
}

# Time a block
proc timeit {body} {
    set start [clock microseconds]
    uplevel 1 $body
    set elapsed [expr {[clock microseconds] - $start}]
    puts "Elapsed: ${elapsed}us"
}

timeit {
    lsort [lrepeat 10000 {*}{z y x w v u t s r q p}]
}
```

---

## Argument Parsing

### Options with array set
```tcl
proc createWidget {path args} {
    array set opts {-color red -size 10 -visible true}
    array set opts $args

    # Use $opts(-color), $opts(-size), etc.
}

createWidget .btn -color blue -size 20
```

### Options with dict
```tcl
proc createWidget {path args} {
    set opts [dict merge {-color red -size 10 -visible true} $args]
    set color [dict get $opts -color]
}
```

### Variadic with args
```tcl
proc log {level args} {
    set msg [join $args " "]
    puts "\[$level\] $msg"
}

log INFO "Processing file" $filename
```

---

## Safe Command Construction

### Use list for building commands
```tcl
# SAFE
set cmd [list open $untrustedFilename r]
eval $cmd

# MODERN (8.5+) -- no eval needed
open $untrustedFilename r

# For callbacks
set callback [list myProc $arg1 $arg2]
{*}$callback $extraArg
```

### Callbacks Should Be Command Prefixes
```tcl
# WRONG -- limits caller
proc notify {callback data} {
    $callback $data    ;# Only works with single-word commands
}

# RIGHT -- command prefix with expansion
proc notify {callback data} {
    {*}$callback $data    ;# Works with [list myCmd $presetArg]
}
```

### namespace code for Deferred Evaluation
```tcl
# Capture current namespace for later execution
set script [namespace code {myProc arg1 arg2}]
```

---

## Namespace Ensembles

```tcl
namespace eval myapp {
    namespace export {[a-z]*}    ;# Export lowercase-starting commands
    namespace ensemble create

    proc start {args} { ... }
    proc stop {} { ... }
    proc status {} { ... }
}

myapp start -verbose
myapp status
```

### Avoiding Name Collisions
If your ensemble has a subcommand named `set`, the implementing proc shadows the global `set`:

```tcl
namespace eval myapp {
    namespace ensemble create -map {set set_ get get_}

    proc set_ {key value} {
        # "set" works normally here because proc is named "set_"
        variable data
        set data($key) $value
    }

    proc get_ {key} {
        variable data
        return $data($key)
    }
}
```

---

## Constants as Procedures

```tcl
proc const {name value} {
    proc $name {} [list return $value]
}

const PI 3.14159265358979
const MAX_RETRIES 5

puts [PI]            ;# 3.14159265358979
puts [MAX_RETRIES]   ;# 5
```

---

## The lshift Idiom

```tcl
proc lshift {listVar} {
    upvar 1 $listVar lst
    set first [lindex $lst 0]
    set lst [lreplace $lst[set lst {}] 0 0]   ;# K combinator for copy-free
    return $first
}

set queue {a b c d}
set next [lshift queue]    ;# "a", queue is now {b c d}
```

---

## Portable Shell Scripts

```tcl
#!/bin/sh
# the next line restarts using tclsh \
exec tclsh "$0" "$@"

# Tcl code starts here
puts "Running on $tcl_platform(platform)"
```

The backslash continues the comment in Tcl (hiding the `exec`) but `sh` sees it as part of the comment and executes the next line.

---

## Package and Namespace Structure

```tcl
package provide mypackage 1.0

namespace eval ::mypackage {
    namespace export processData configure

    variable config
    dict set config default_timeout 30

    proc processData {input} {
        variable config
        # ...
    }

    proc configure {args} {
        variable config
        set config [dict merge $config $args]
    }
}
```

**Rules:**
- Every package gets its own namespace (same name)
- No global variables or global procs in packages
- Export list first thing inside `namespace eval`
- Avoid side effects when loading

---

## Boolean Values

Use `eq`/`ne` for string comparison in expressions, not `==`/`!=`:
```tcl
# WRONG -- == can do surprising numeric coercion
if {$status == "ready"} { ... }

# RIGHT
if {$status eq "ready"} { ... }
```

For boolean flags, both `1`/`0` and `true`/`false` work. Community convention leans toward `1`/`0` for variables, `true`/`false` for readability in config-like contexts.

---

## Defensive Programming

### Use list to protect values in generated scripts
```tcl
# Even when current value doesn't need quoting, future changes might
append script "set var [list $value]\n"    ;# Always safe
```

### Validate early
```tcl
proc processFile {filename} {
    if {![file exists $filename]} {
        return -code error -errorcode {APP FILE MISSING} \
            "File not found: $filename"
    }
    if {![file readable $filename]} {
        return -code error -errorcode {APP FILE PERM} \
            "Cannot read: $filename"
    }
    # proceed...
}
```

---

## Testing Conventions

- One test file per source file: `http.test` for `http.tcl`
- Test both branches of every `if`
- Test loops with 0, 1, and 2+ iterations
- For list removal: test first, last, only, middle elements
- Write failing test BEFORE fixing a bug
- Tests must be independent (no shared state between tests)
