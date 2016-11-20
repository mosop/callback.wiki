[WIP]

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :save

  before_save name: :smiley do
    puts ":)"
  end
end

Record.callbacks_for(:save)["smiley"].yield # => ":)"
```