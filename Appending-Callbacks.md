A callback is a Proc(T, Nil) object and invoked in the `T#run_callbacks` method. To set a callback  to be invoked, append the callback into a callback group using *appenders*.

An appender is a method for appending callbacks to callback groups.

An appender is one of:

* before
* around
* after

The names mean periods. The periods indicate when appended callbacks are invoked in T#run_callbacks.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before :save, ->(o : Record) {
    # ...
    nil
  }
end
```

## Passing Blocks

You can also pass blocks to appenders instead procs. By passing a block, you don't need to explicitly specify an argument and a return value.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before :save do |o|
    # ...
    nil
  end

  before :save do # an argument is not required.
    # ...
    nil
  end

  before :save do
    # nil is not required too.
  end
end
```