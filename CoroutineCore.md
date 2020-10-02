# CoroutineCore wiki

## Main Info
This is a sub-addon and full on addon in VExtensions, it adds *coroutines* yes, *lua coroutines* to expression2. These work by isolating user defined functions and allowing the chip to run them in separate e2 instances.

Basically, you can run separate e2s in e2 that can also do stuff like sleep for a few seconds and yield to avoid quota.

To enable/disable this, use the concommand wire_expression2_extension_{enable/disable} coroutines

You can find the actual full addon here: https://github.com/Vurv78/E2-CoroutineCore

## Documentation

### coroutine(string udf)
Creates a coroutine object to be run with xco:resume()

### ![Coroutine](https://raw.githubusercontent.com/wiki/wiremod/wire/Type-ComplexNumber.png) = coroutineRunning()
Returns the current e2 coroutine running, else nothing

### ![String](https://raw.githubusercontent.com/wiki/wiremod/wire/Type-String.png) = coroutine:status()
Returns a string of the status of the coroutine, 'dead' for finished, 'suspended' for yielded, and 'running' for obvious reasons

### coroutine:wait(number secondstowait)
Makes a coroutine wait for n amount of seconds, in this time, it is yielded and cannot be resumed (Like sleep() in python)

### coroutine:yield()
Makes the coroutine pause until it is resumed again. It will remember everything that is happening

### ![Coroutine](https://raw.githubusercontent.com/wiki/wiremod/wire/Type-ComplexNumber.png) = coroutine:reboot()
Returns a coroutine object that behaves as if the coroutine given was never started or was reset, 'rebooting' it