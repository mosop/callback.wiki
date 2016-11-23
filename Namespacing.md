Passing the `:namespace` argument to Callback.enable, you can use the callback features in your own namespace.

```crystal
class ClassAlreadyUsingNames
  def self.define_callback_group
    #...
  end
end

class MyClass < ClassAlreadyUsingNames
  Callback.enable namespace: "my"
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