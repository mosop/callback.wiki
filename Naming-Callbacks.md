You can name a callback for getting it later.

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :validate

  after_validate :smiley do |rec|
    rec.smile
  end

  def smile
    puts ":)"
  end
end

Record.callbacks_for_validate[:smiley].call(Record.new) # => ":)"
```