## Callback.enable and callback!

`Callback.enable` defines a `callback!` macro method into a specified class. The callback! method enables the class to use the Crystal Callback features.

```crystal
require "callback"

Callback.enable Reference

class MyClass
  callback!
end
```

You can also limit the scope.

```crystal
require "callback"

class MyClass
  Callback.enable MyClass
  callback!
end

class AnotherClass
  callback! # raises a compile error
end
```