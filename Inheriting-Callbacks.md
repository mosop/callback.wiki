Callbacks are inherited by subclasses.

```crystal
require "callback"
Callback.enable Reference

class Super
  callback!
  define_callback_group :super

  before :super do
    puts "super"
  end
end

class Sub < Super
  before :super do
    "super in sub"
  end
end

Super.new.run_callbacks :super {}
Sub.new.run_callbacks :super {}
```

This prints:

```
super
super
super in sub
```