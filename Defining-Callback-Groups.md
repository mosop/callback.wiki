A callback group is a named set of callbacks. To define a callback group, call `define_callback_group`:

```crystal
class Record
  Callback.enable
  define_callback_group :save
end
```