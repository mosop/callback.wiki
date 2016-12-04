```crystal
require "callback"

class Emitter
  Callback.enable
  define_callback_group :event

  on_event do
    puts "static"
  end
end

group = Emitter.new_callback_group_for_event
Emitter.on_event group: group do
  puts "dynamic"
end
group.run Emitter.new
```

This prints:

```
static
dynamic
```