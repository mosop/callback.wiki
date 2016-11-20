Each callback group has a callback type. A callback type is Proc(T, Nil) as default. T is a class that defines a corresponding callback group.

To specify your own callback type, use the `proc_type` argument:

```crystal
define_callback_group :group, proc_type: Proc(Int32, String)
```

This defines a callback type as Proc(T, Int32, String). The first type is always T.