A callback group is a named set of callbacks. To define a callback group, call `define_callback_group`:

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save
end
```