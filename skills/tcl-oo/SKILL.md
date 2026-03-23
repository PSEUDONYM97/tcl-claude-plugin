---
name: tcl-oo
description: "Use when writing object-oriented Tcl with TclOO (Tcl 8.6). Contains patterns for class creation with oo::class, method definition, constructor/destructor, self/my/next dispatch, mixins, filters, class variables, singleton pattern, and migration from Itcl or Snit."
---

# Tcl 8.6 Object System (TclOO)

## Architecture

- Every class is an object (instance of `oo::class`)
- Every object is an instance of `oo::object` (the root)
- Each object gets its own namespace (deleted on destruction)
- `my` calls internal methods. `self` introspects. `next` chains to superclass.

---

## Creating Classes and Objects

```tcl
# Define a class
oo::class create Animal {
    variable name sound

    constructor {n s} {
        set name $n
        set sound $s
    }

    method speak {} {
        puts "$name says $sound"
    }

    method getName {} {
        return $name
    }

    destructor {
        puts "$name is gone"
    }
}

# Create instances
set dog [Animal new "Rex" "Woof"]    ;# Auto-named
Animal create cat "Whiskers" "Meow"  ;# Named instance

$dog speak         ;# "Rex says Woof"
cat speak          ;# "Whiskers says Meow"

$dog destroy       ;# Runs destructor, deletes object
```

---

## Methods

### Exported vs Unexported
```tcl
oo::class create MyClass {
    # Exported (public) -- lowercase start
    method doWork {} { ... }

    # Unexported (private) -- uppercase start OR explicitly unexported
    method HelperMethod {} { ... }
}

# Or explicitly control export
oo::define MyClass {
    export doWork
    unexport HelperMethod
}
```

Unexported methods are only callable via `my` (from inside the object).

### Forwarded Methods (Delegation)
```tcl
oo::class create Logger {
    variable ch

    constructor {channel} { set ch $channel }

    # Delegate to channel commands
    forward puts puts $ch
    forward flush flush $ch
}
```

---

## Variables

### Class-Level Declaration (Preferred -- Faster)
```tcl
oo::class create Counter {
    variable count    ;# Declared once, available in ALL methods

    constructor {} { set count 0 }
    method increment {} { incr count }
    method value {} { return $count }
}
```

### Per-Method Declaration (Slower)
```tcl
oo::class create Counter {
    constructor {} {
        my variable count
        set count 0
    }
    method increment {} {
        my variable count    ;# Must declare in every method
        incr count
    }
}
```

Class-level `variable` is ~2x faster because resolution happens in C at dispatch time.

### Accessing Object Variables Externally
```tcl
# Get the fully-qualified variable name
set varname [$obj varname count]

# Or evaluate in the object's namespace
$obj eval { set count }
```

---

## Inheritance

```tcl
oo::class create Dog {
    superclass Animal

    constructor {name} {
        next $name "Woof"    ;# Call parent constructor
    }

    method fetch {item} {
        puts "[my getName] fetches the $item"
    }
}

set d [Dog new "Rex"]
$d speak    ;# "Rex says Woof" (inherited)
$d fetch ball
```

### Method Resolution Order

Priority (highest to lowest):
1. Object-specific mixins
2. Superclass mixins (depth-first)
3. Object-specific methods
4. Class methods
5. Superclass methods (depth-first, left-to-right)

### next / nextto
```tcl
method speak {} {
    puts "About to speak:"
    next    ;# Call next implementation in chain
}

# Call a specific superclass implementation
method speak {} {
    nextto Animal    ;# Skip to Animal's speak, bypassing others
}
```

**Filters MUST call `next`** to proceed along the chain.

---

## Mixins

```tcl
oo::class create Serializable {
    method toDict {} {
        set result {}
        foreach v [info object variables [self]] {
            my variable $v
            dict set result $v [set $v]
        }
        return $result
    }
}

oo::class create Loggable {
    method log {msg} {
        puts "[clock format [clock seconds]]: $msg"
    }
}

oo::define Dog mixin Serializable Loggable
set d [Dog new "Rex"]
$d log "Created"
puts [$d toDict]
```

---

## Filters (Interceptors)

Filters wrap EVERY method call on an object:

```tcl
oo::class create Traced {
    filter TraceFilter

    method TraceFilter {args} {
        puts "-> [self method] $args"
        set result [next {*}$args]
        puts "<- [self method] = $result"
        return $result
    }
}

oo::define Dog mixin Traced
```

**Filter rules:**
- Filters MUST call `next` and return its result
- Filters fire for every method invocation on the object
- Use `self target` to see which method is being filtered

---

## self -- Introspection Inside Methods

```tcl
method example {} {
    self              ;# Current object name
    self class        ;# Class where THIS method is defined (not instance's class)
    self method       ;# Current method name
    self namespace    ;# Object's unique namespace
    self caller       ;# Who called this method: {class obj method}
    self next         ;# Next implementation in chain (or empty)
}
```

**Gotcha:** `self class` returns the DEFINING class, not the instance's class. For the instance's class: `info object class [self]`.

---

## Common Patterns

### Singleton (via Metaclass)
```tcl
oo::class create Singleton {
    superclass oo::class
    variable instance

    method create {name args} {
        if {![info exists instance]} {
            set instance [next $name {*}$args]
        }
        return $instance
    }

    method new args {
        if {![info exists instance]} {
            set instance [next {*}$args]
        }
        return $instance
    }
}

Singleton create AppConfig {
    variable settings
    constructor {} { set settings {} }
}
```

### Callbacks for Event Handlers
```tcl
# Inside a method, create a callback that invokes a method on this object
method startListening {sock} {
    chan event $sock readable [list [namespace which my] onData $sock]
}
```

The `[namespace which my]` trick captures the object's `my` command for callbacks.

### Option/Configure Pattern
```tcl
oo::class create Configurable {
    variable options

    constructor {args} {
        set options [dict merge [my defaults] $args]
    }

    method defaults {} {
        return {-color red -size 10 -visible true}
    }

    method configure {args} {
        if {[llength $args] == 0} {
            return $options
        } elseif {[llength $args] == 1} {
            return [dict get $options [lindex $args 0]]
        } else {
            set options [dict merge $options $args]
        }
    }
}
```

### Class Variables (Shared State)
```tcl
oo::class create Counted {
    self variable instanceCount

    constructor {} {
        # Access class-level variable
        namespace upvar [info object namespace [self class]] instanceCount count
        incr count
    }
}
oo::define Counted self variable instanceCount
oo::define Counted self method getCount {} {
    my variable instanceCount
    return $instanceCount
}
```

---

## Object Introspection (info)

```tcl
info object class $obj              ;# Object's class
info object methods $obj            ;# Object-specific methods
info object mixins $obj             ;# Object's mixins
info object variables $obj          ;# Declared variables
info object isa object $obj         ;# Is it an object?
info object isa class $obj          ;# Is it a class?

info class instances $cls           ;# All instances
info class methods $cls             ;# Class methods
info class superclasses $cls        ;# Parent classes
info class subclasses $cls          ;# Child classes
info class mixins $cls              ;# Class mixins
info class constructor $cls         ;# Constructor arg list
info class definition $cls $method  ;# {arglist body} of method
```

---

## Migration Notes

### From Itcl
- Itcl auto-exposes all instance variables to all methods. TclOO requires explicit `variable` declarations.
- `itcl::class` -> `oo::class create`
- TclOO adds mixins and filters that Itcl lacks.

### From Snit
- Snit `delegate method` -> TclOO `forward`
- Snit has built-in `-option`/`configure`/`cget`. TclOO needs manual implementation (see Configurable pattern above).
- TclOO object creation is ~17x faster than Snit (121K vs 7K objects/sec).

---

## Common Mistakes

1. **Forgetting `next` in constructors** -- superclass constructor doesn't run
2. **Forgetting `next` in filters** -- breaks the entire method chain
3. **Using `self class` for instance's class** -- it returns the defining class, not instance's class
4. **Not declaring variables** -- methods can't see object variables without `variable` declaration
5. **Destroying a class** -- destroys ALL subclasses, instances, and mixed-in objects
