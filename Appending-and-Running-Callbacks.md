## Appending Callbacks

A callback is a Proc(T, Nil) object and invoked in the `T#run_callbacks` method. To set a callback  to be invoked, append the callback into a callback group using *appenders*.

## Appenders

An appender is a method for appending callbacks to callback groups.

An appender is one of the following periods:

* before
* around
* after

The periods mean when appended callbacks are invoked in T#run_callbacks.

##
 For example, callbacks appended by a before appender are invoked before a main block is yielded.