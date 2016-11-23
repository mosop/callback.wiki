Each callback group has a callback type. A callback type is Proc(T, Nil) as default. T is a class that defines a corresponding callback group.

To specify a custom type, use the `proc_type` argument.

```crystal
require "callback"
Callback.enable Reference

class AgeOfMajority
  callback!
  define_callback_group :check, proc_type: Proc(Int32, String)

  on_check :smiley do |o, i|
    i >= o.age ? ":)" : ":P"
  end

  getter age : Int32

  def initialize(@age)
  end
end

aom = AgeOfMajority.new(18)
aom.run_callbacks_for_check(25) do |results|
  puts results[:smiley]
end
aom.run_callbacks_for_check(15) do |results|
  puts results[:smiley]
end
```

This prints:

```
:)
:P
```

Node: The first type of a callback is always T.