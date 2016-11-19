T#run_callbacks yields a passed block with invoking appended callbacks. yielding a block and invoking callbacks are processed in the following order.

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

  before :around do
    puts "around"
  end
  
  before :after do
    puts "after"
  end

  def save
    run_callbacks :save do
      puts "yield"
    end
  end
end
```

This prints:

```
before
around
yield
around
after
```

## Accessing an Instance in Procs



 