A callback group is a named set of callbacks. To define a callback group, call `define_callback_group`:

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save
end
```

## Specifying Callback Types

Each callback group has a callback type. A callback type is Proc(T, Nil) as default. T is a class that defines a corresponding callback group.

To specify your own callback type, use the `proc_type` argument:

```crystal
define_callback_group :group, proc_type: Proc(Int32, String)
```

This defines a callback type as Proc(T, Int32, String). The first variable type is always T.