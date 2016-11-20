[WIP]

```crystal
require "callback"
Callback.enable Reference

class Record
  callback!
  define_callback_group :validate

  after_validate :smiley do
    puts ":)"
  end
end

Record.callbacks_for(:vaidate)["smiley"].yield # => ":)"
```