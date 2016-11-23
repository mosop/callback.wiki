Passing the `:namespace` argument to Callback.enable, you can use the callback features in your own namespace.

```crystal
class MyClass < ClassUsingManyNames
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