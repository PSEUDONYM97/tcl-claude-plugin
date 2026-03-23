---
name: tcl-io-and-events
description: "Use when doing Tcl file I/O, socket programming, channel configuration, event-driven programming, exec/process management, or coroutines. Contains patterns for open/read/write/close, chan configure, fileevent, after/vwait, coroutine generators, exec pipeline gotchas, and clock formatting."
---

# Tcl 8.6 I/O, Events, and System

## File I/O

### Basic Read/Write
```tcl
# Read entire file
set f [open $filename r]
set data [read $f]
close $f

# Read line by line
set f [open $filename r]
while {[gets $f line] >= 0} {
    # process $line
}
close $f

# Write
set f [open $filename w]
puts $f "content"
close $f

# Append
set f [open $filename a]
puts $f "more content"
close $f
```

### Binary Mode
```tcl
set f [open $filename rb]
set data [read $f]
close $f

# Or configure after open
set f [open $filename r]
chan configure $f -translation binary
```

### Channel Configuration
```tcl
chan configure $ch -encoding utf-8        ;# Character encoding
chan configure $ch -translation auto      ;# Line ending handling
chan configure $ch -buffering line        ;# Flush on newline
chan configure $ch -blocking 0            ;# Non-blocking mode
```

| Option | Values | Default |
|--------|--------|---------|
| `-blocking` | 0/1 | 1 |
| `-buffering` | full/line/none | full (files), line (stdio) |
| `-encoding` | encoding name | system encoding |
| `-translation` | auto/binary/cr/crlf/lf | auto |
| `-eofchar` | char | `\x1A` on Windows input |

### EOF Detection
```tcl
# Check AFTER read attempt, not before
while {[gets $f line] >= 0} {
    # process
}
# Now [eof $f] is true

# Without variable: empty string from EOF is indistinguishable from empty line
# Always use the variable form with gets for reliable EOF detection
```

### Temporary Files (8.6)
```tcl
set ch [file tempfile tmpname ".txt"]
puts $ch "temp data"
close $ch
# $tmpname contains the path
```

---

## Command Pipelines (exec)

### Basic Usage
```tcl
set output [exec grep -i "error" $logfile]
set output [exec ls -la | sort -k5 -n]   ;# Pipes work

# Capture stderr too
set output [exec command 2>@1]

# Run in background
set pids [exec command &]
```

### No Shell Substitution
`exec` does NOT use a shell. No globbing, no `~`, no `$VAR` expansion.
```tcl
# WRONG -- no glob expansion
exec ls *.tcl

# RIGHT
exec ls {*}[glob *.tcl]

# WRONG -- no env var expansion
exec echo $HOME

# RIGHT
exec echo $env(HOME)
```

### Windows Gotchas
```tcl
# Shell builtins need cmd.exe
exec cmd.exe /c dir
exec {*}[auto_execok dir]

# Open file with associated application
exec {*}[auto_execok start] {} [file nativename $path]
```

### Error Handling
Non-zero exit codes generate Tcl errors:
```tcl
try {
    set output [exec grep "pattern" $file]
} trap CHILDSTATUS {result opts} {
    # grep returns 1 when no match -- not really an error
    set output ""
}

# Or use catch
if {[catch {exec grep "pattern" $file} output]} {
    set output ""   ;# No matches
}
```

### Pipeline Errors Surface on close
```tcl
set pipe [open |[list command args] r]
set data [read $pipe]
# Errors from the command are reported HERE, not during read:
close $pipe
```

---

## File Operations

```tcl
file exists $path               ;# Boolean
file isdirectory $path          ;# Boolean
file isfile $path               ;# Boolean
file size $path                 ;# Bytes
file type $path                 ;# file/directory/link/etc
file mtime $path                ;# Modification time (epoch seconds)
file extension $path            ;# ".tcl" (includes dot)
file rootname $path             ;# Strip extension
file tail $path                 ;# Filename without directory
file dirname $path              ;# Directory without filename
file join $dir $subdir $file    ;# Platform-safe path construction
file normalize $path            ;# Canonical absolute path
file mkdir $dir                 ;# Creates parents, no error if exists
file copy -force $src $dst      ;# Copy
file rename -force $old $new    ;# Move/rename
file delete -force $path        ;# Delete (recursive for dirs)
```

**Always use `file join`** for path construction -- never string concatenation.

---

## Event Loop

### after -- Scheduling
```tcl
after 1000 {puts "1 second later"}      ;# Schedule (returns cancel ID)
after 1000                                ;# Blocking sleep (NO events processed!)
after cancel $id                          ;# Cancel scheduled event
after idle {puts "when idle"}            ;# Run when event loop is idle
after info                                ;# List pending events
```

**Gotcha:** Scheduled commands only execute if the app enters the event loop. In tclsh, you must use `vwait` or `update`.

### vwait -- Enter Event Loop
```tcl
vwait varname    ;# Process events until $varname is written
vwait forever    ;# Common pattern for servers
```

**CRITICAL:** Nested vwait calls can deadlock. The outer vwait cannot return until all inner vwaits complete.

```tcl
# DANGEROUS
vwait result1
# Inside an event handler triggered by vwait:
vwait result2    ;# Inner vwait blocks outer from returning
```

**8.6 alternative:** Use coroutines instead of nested vwait.

### fileevent -- Event-Driven I/O
```tcl
chan configure $sock -blocking 0 -buffering line

# Read handler
chan event $sock readable [list handleRead $sock]

proc handleRead {sock} {
    if {[eof $sock]} {
        close $sock
        return
    }
    gets $sock line
    # process $line
}

# Write handler (for flow control)
chan event $sock writable [list handleWrite $sock]
```

### update -- Process Pending Events
```tcl
update              ;# Process all pending events
update idletasks    ;# Only idle callbacks
```

Same reentrancy risks as nested vwait. Use sparingly.

---

## Sockets

### Client
```tcl
set sock [socket $host $port]
chan configure $sock -buffering line -encoding utf-8
puts $sock "request"
flush $sock
gets $sock response
close $sock

# Async connection
set sock [socket -async $host $port]
chan configure $sock -blocking 0
chan event $sock writable [list onConnect $sock]
```

### Server
```tcl
proc acceptConnection {sock addr port} {
    chan configure $sock -buffering line -encoding utf-8 -blocking 0
    chan event $sock readable [list handleClient $sock]
}

set serverSock [socket -server acceptConnection $port]
vwait forever   ;# Enter event loop
```

**Gotcha:** Socket default encoding is system encoding, not UTF-8. Always set explicitly.

---

## Coroutines (8.6)

### Generator Pattern
```tcl
proc counter {} {
    yield   ;# First yield returns control to creator
    set i 0
    while 1 {
        yield $i
        incr i
    }
}

coroutine myCounter counter
myCounter    ;# Returns 0
myCounter    ;# Returns 1
myCounter    ;# Returns 2
rename myCounter {}   ;# Destroy
```

### Accumulator Pattern
```tcl
coroutine sum apply {{} {
    set total 0
    while 1 {
        incr total [yield $total]
    }
}}
sum 10    ;# Returns 10
sum 20    ;# Returns 30
sum 5     ;# Returns 35
```

### Async I/O Without Nested vwait
```tcl
# Coroutine-based async read
proc asyncGets {ch} {
    chan event $ch readable [info coroutine]
    yield
    chan event $ch readable {}
    return [gets $ch]
}
```

### Introspection
```tcl
info coroutine    ;# Current coroutine name (empty if not in one)
```

---

## clock -- Time Operations

```tcl
clock seconds                    ;# Current epoch seconds
clock milliseconds               ;# Current epoch milliseconds
clock format [clock seconds] -format "%Y-%m-%d %H:%M:%S"
clock scan "2024-01-15" -format "%Y-%m-%d"    ;# Parse to epoch

# Add time
clock add $time 1 day -timezone :UTC
clock add $time 2 hours 30 minutes
```

**Key format tokens:** `%Y` (4-digit year), `%m` (month), `%d` (day), `%H` (hour 00-23), `%M` (minute), `%S` (second), `%Z` (timezone), `%s` (epoch).

**Gotchas:**
- ALWAYS use `-format` with `clock scan`. Free-form parsing is deprecated and ambiguous.
- Month arithmetic clamps: Jan 31 + 1 month = Feb 28/29, NOT Mar 3.
- Default locale is root `{}`, not system locale.

---

## glob -- File Matching

```tcl
glob *.tcl                       ;# Match in current dir
glob -directory $dir *.tcl       ;# Match in specific dir
glob -nocomplain *.xyz           ;# No error if no matches (returns {})
glob -types {f r} *.tcl          ;# Only readable regular files
glob -tails -directory $dir *    ;# Return just filenames, not paths
```

**Gotcha:** Results are UNSORTED. Use `lsort [glob ...]` if order matters.

---

## source -- Load Scripts

```tcl
source $filename
source -encoding utf-8 $filename    ;# Explicit encoding
```

`return` inside a sourced file stops evaluation and returns from `source`. `\x1A` (Ctrl-Z) terminates reading on all platforms.

---

## Efficient Channel Copy

```tcl
# Synchronous
chan copy $inputChan $outputChan

# With size limit
chan copy $inputChan $outputChan -size 4096

# Asynchronous (non-blocking)
chan copy $inputChan $outputChan -command [list copyDone]
```
