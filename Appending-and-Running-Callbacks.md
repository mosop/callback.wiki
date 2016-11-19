## Callbacks

A callback is a Proc(T, Nil) object and invoked in the `T#run_callbacks` method. T is a class having a callback group that the callback is appended into.

## Appenders

An appender is a method that appends a callback to a callback group.

An appender is one of the following periods:

* before
* around
* after

The periods mean when appended callbacks are invoked in T#run_callbacks. For example, callbacks appended by a before appender are invoked before a main block is yielded.