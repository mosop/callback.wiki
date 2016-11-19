## Defining Callback Groups

A callback group is a named set of procs. To define a callback group, call `define_callback_group`:

```crystal
class Record
  callback!
  define_callback_group :save
end

Record.callback_groups # => a Record::CallbackGroup instance
```