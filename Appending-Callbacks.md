A callback is a Proc object and invoked in the `T#run_callbacks` method. To set a callback  to be invoked, append the callback into a callback group using *appenders*.

An appender is a method for appending callbacks into callback groups.

An appender is one of:

* before
* around
* after
* on

The names mean phases. The phases indicate when appended callbacks are invoked in T#run_callbacks. For more information about the phases, see [[Running Callbacks]].

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before_save, ->(o : Record) {
    # ...
    nil
  }
end
```

## Passing Blocks

You can also pass blocks to appenders instead procs. If a result type of a callback is Nil, you don't need to explicitly specify a return value.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before_save do |o|
    nil # works
  end

  before_save do |o|
    # also works
  end
end
```