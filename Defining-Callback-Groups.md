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