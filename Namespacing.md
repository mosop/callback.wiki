Passing the `:namespace` argument to Callback.enable, you can use the callback features in your own namespace.

```crystal
require "callback"
Callback.enable Reference, namespace: "my"

class MyClass
  my_callback!
  define_my_callback_group :group

  before_my_group do
    # ...
  end

  def invoke
    run_my_callbacks_for_group do
      # ...
    end
  end
end
```