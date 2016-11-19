T#run_callbacks yields a passed block with invoking appended callbacks. Yielding a block and invoking callbacks are processed in the following order.

1. invoking callbacks appended by a before appender
1. invoking callbacks appended by an around appender
1. yielding a block
1. invoking callbacks appended by an around appender
1. invoking callbacks appended by an after appender
 
```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before :save do
    puts "before"
  end

  around :save do
    puts "around"
  end
  
  after :save do
    puts "after"
  end

  def save
    run_callbacks :save do
      puts "yield"
    end
  end
end

rec = Record.new
rec.save
```

This prints:

```
before
around
yield
around
after
```

## Accessing an Instance in Callbacks

You can access a T instance with the first argument in callbacks.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before :save do |o|
    o.validate
  end

  def validate
    puts "validate"
  end

  def save
    run_callbacks :save do
      puts "save"
    end
  end
end

rec = Record.new
rec.save
```

This prints:

```
validate
save
```