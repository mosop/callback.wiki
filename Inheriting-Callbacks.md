Callbacks are inherited by subclasses.

```crystal
require "callback"
Callback.enable Reference

class Super
  callback!
  define_callback_group :super

  before_super do
    puts "super"
  end
end

class Sub < Super
  before_super do
    "super in sub"
  end
end

Super.new.run_callbacks_for_super {}
Sub.new.run_callbacks_for_super {}
```

This prints:

```
super
super
super in sub
```