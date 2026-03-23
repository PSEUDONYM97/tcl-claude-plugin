---
name: tcl-error-handling
description: "Use when implementing Tcl error handling, try/catch/throw/trap blocks, structured error codes, or debugging Tcl exceptions. Contains patterns for try/trap/finally (8.6), catch with options dict, error code conventions, re-raising errors, and the trap-ordering gotcha."
---

# Tcl 8.6 Error Handling

## try/trap/finally (8.6 -- Preferred)

```tcl
try {
    set f [open $filename]
    set data [read $f]
} trap {POSIX ENOENT} {} {
    puts "File not found: $filename"
} trap {POSIX EISDIR} {} {
    puts "Is a directory: $filename"
} on error {result opts} {
    puts "Unexpected error: $result"
} finally {
    catch {close $f}
}
```

### Handler Types

**`on code {resultVar optionsVar} body`** -- Match by return code:
- `on ok` -- normal return (code 0)
- `on error` -- error (code 1)
- `on return` -- return signal (code 2)
- `on break` -- break signal (code 3)
- `on continue` -- continue signal (code 4)

**`trap pattern {resultVar optionsVar} body`** -- Match by `-errorcode` prefix:
```tcl
trap {ARITH DIVZERO} {msg opts} { ... }    ;# Matches -errorcode starting with ARITH DIVZERO
trap {POSIX ENOENT} {} { ... }             ;# Matches file-not-found
trap {CHILDSTATUS} {msg opts} { ... }      ;# Matches failed exec
```

### CRITICAL: Handler Order Matters

Handlers are evaluated in order. First match wins. Put specific traps BEFORE generic `on error`:

```tcl
# WRONG -- on error catches everything, traps never fire
try { ... } on error {msg} { ... } trap {POSIX ENOENT} {} { ... }

# RIGHT -- specific traps first
try { ... } trap {POSIX ENOENT} {} { ... } on error {msg} { ... }
```

`on error` is equivalent to `trap {}` (matches any error code).

### finally Always Runs

The `finally` block executes regardless of success, error, or handler errors. Use for cleanup:
```tcl
try {
    set db [openDatabase]
    # ... operations ...
} finally {
    catch {closeDatabase $db}   ;# catch in case $db wasn't set
}
```

If an error occurs in a handler or finally block, the original error is stored under the `-during` key in the options dict.

---

## catch (Traditional)

```tcl
if {[catch {expression or command} result opts]} {
    # Error occurred
    # $result = error message
    # $opts = dict with -code, -errorinfo, -errorcode, -errorline, -errorstack
} else {
    # Success
    # $result = return value
}
```

**Return codes from catch:**
| Code | Meaning |
|------|---------|
| 0 | OK (TCL_OK) |
| 1 | Error (TCL_ERROR) |
| 2 | Return (TCL_RETURN) |
| 3 | Break (TCL_BREAK) |
| 4 | Continue (TCL_CONTINUE) |

**Gotcha:** `return` inside a catch produces code 2, not 1. `if {[catch {code with return}]}` will be true (non-zero), which can be confused with an error.

```tcl
# To properly handle all cases:
set code [catch {body} result opts]
switch $code {
    0 { # OK }
    1 { # Error }
    2 { # Return }
    3 { # Break }
    4 { # Continue }
}
```

---

## Raising Errors

### throw (8.6 -- Preferred)
```tcl
throw {APP CONFIG MISSING} "Configuration file not found"
throw {APP AUTH EXPIRED} "Session token has expired"
```

`type` must be a list. Convention: most general to most specific. Pairs with `trap`:
```tcl
try {
    loadConfig
} trap {APP CONFIG MISSING} {msg} {
    createDefaultConfig
} trap {APP CONFIG} {msg} {
    # Catches any APP CONFIG error
}
```

### error (Traditional)
```tcl
error "something went wrong"                           ;# Simple
error "bad value" {} {APP BADVALUE}                    ;# With error code
```

### return -code error (Cleanest Stack Traces)
```tcl
proc validate {value} {
    if {$value < 0} {
        return -code error -errorcode {APP VALIDATE RANGE} \
            "Value must be non-negative: $value"
    }
}
```

This produces cleaner stack traces than `error` because it reports the caller's context.

---

## Re-Raising Errors

Preserve the full error context when catching and re-throwing:

```tcl
# With try
try {
    dangerousOperation
} on error {result opts} {
    log "Error: $result"
    return -options $opts $result    ;# Re-raise with original context
}

# With catch
if {[catch {dangerousOperation} result opts]} {
    log "Error: $result"
    return -options $opts $result
}
```

**Never** just `error $result` -- that destroys the original stack trace.

---

## Error Code Conventions

Error codes are lists, checked by prefix matching with `trap`:

```tcl
# Standard Tcl error codes
{ARITH DIVZERO {divide by zero}}        ;# Arithmetic errors
{ARITH DOMAIN}                           ;# Math domain error
{POSIX ENOENT {no such file}}           ;# POSIX errors
{CHILDSTATUS pid exitcode}              ;# exec non-zero exit
{CHILDKILLED pid signal msg}            ;# exec killed by signal
{TCL LOOKUP INDEX value}                ;# Bad index lookup
{NONE}                                   ;# Default (from bare error/throw)

# Application error codes (convention)
{APP MODULE SPECIFIC_ERROR}              ;# Your app's errors
```

### Reading Error Info
```tcl
try {
    riskyOp
} on error {msg opts} {
    set code      [dict get $opts -errorcode]     ;# Machine-readable
    set trace     [dict get $opts -errorinfo]     ;# Stack trace
    set line      [dict get $opts -errorline]     ;# Line number
    set stack     [dict get $opts -errorstack]    ;# 8.6 structured stack
}
```

The `-errorstack` (8.6) provides machine-readable call stack with alternating tokens: `CALL`, `UP`, `INNER`.

---

## Patterns

### Safe Resource Management
```tcl
proc withFile {filename mode varName body} {
    upvar 1 $varName fh
    set fh [open $filename $mode]
    try {
        uplevel 1 $body
    } finally {
        close $fh
    }
}

withFile "/tmp/data.txt" r f {
    set data [read $f]
}
```

### Retry with Backoff
```tcl
proc retry {maxAttempts body} {
    for {set attempt 1} {$attempt <= $maxAttempts} {incr attempt} {
        try {
            return [uplevel 1 $body]
        } on error {msg opts} {
            if {$attempt == $maxAttempts} {
                return -options $opts $msg
            }
            after [expr {$attempt * 1000}]
        }
    }
}
```

### Default Value on Error
```tcl
proc getOrDefault {body default} {
    try {
        return [uplevel 1 $body]
    } on error {} {
        return $default
    }
}

set val [getOrDefault {dict get $config key} "fallback"]
```

### Assertion Errors vs Expected Errors
```tcl
# Expected error -- user-friendly message
trap {APP CONFIG} {msg} {
    puts stderr "Configuration error: $msg"
    exit 1
}

# Assertion error -- include errorcode for bug reporting
trap {APP ASSERT} {msg opts} {
    set code [dict get $opts -errorcode]
    reportBug $msg $code [dict get $opts -errorinfo]
}
```

---

## Common Mistakes

### Bare catch Masking All Errors
```tcl
# BAD -- silently swallows everything including bugs
catch { complexOperation }

# GOOD -- handle specific errors
try {
    complexOperation
} trap {EXPECTED ERROR} {} {
    # handle
}
```

### Not Checking catch Return Code
```tcl
# BAD -- doesn't distinguish OK from error
catch {open $f} result
puts $result   ;# Could be a channel ID or an error message!

# GOOD
if {[catch {open $f} result]} {
    puts "Error: $result"
} else {
    set fh $result
}
```

### Large catch Blocks
```tcl
# BAD -- hard to know what failed
catch {
    set f [open $file]
    set data [read $f]
    close $f
    processData $data
    writeResults $output
} err

# BETTER -- narrow scope
set f [open $file]
try {
    set data [read $f]
} finally {
    close $f
}
processData $data
```
