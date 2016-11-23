run_callbacks_for_* returns a result value returned from a yielded block.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  def save
    run_callbacks_for_save do
      ":)"
    end
  end
end

Record.new.save # => ":)"
```

run_callbacks_for_* also stores all values returned from callbacks.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :validate, proc_type: Proc(Bool)

  getter name : String
  getter email : String?

  def initialize(@name, @email = nil)
  end

  on_validate :mosop? do |o|
    o.name == "mosop"
  end

  on_validate do |o|
    !o.email.nil?
  end

  def validate
    run_callbacks_for_validate do |results|
      results.values.all? ? ":)" : ":P"
    end
  end
end

rec = Record.new(name: "mosop")
rec.validate # => ":P"
results = rec.callback_results_for_validate
results.values # => [true, false]
results[:mosop?] # => true
```

