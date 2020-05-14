A very powerful feature of **I2 Messaging** how messages are dispatched to their subscribers. 

The `ThreadPolicyManager` manages thread related policies on a per domain basis.

Table of thread policies:
|Policy|Default|To Enable|Description|
|:------:|-------|:---------:|-----------|
|CURRENT|enabled|N/A|message will be dispatched using the same thread where the `MessageBus.post*()` is invoked|
|DISPATCH|disabled|`enableDispatchThreadPolicy()` `disableDispatchThreadPolicy()`|all messages by default are sent on a dedicated *dispatch* thread|
|MAIN|disabled|`attachMainThreadDispatcher()`|depending on the framework, the framework attaches the domain's `ThreadPolicyManager` to the main thread|
|POOL|disabled|`enableThreadPoolPolicy()` `disableThreadPoolPolicy()`|a pool `ExecutorService` is allocated and messages are dispatched over the services in different threads|
|CUSTOM|disabled||a policy that is reserved for user's own custom thread policy|

By default, all dispatching is done on the `ThreadPolicy.CURRENT` thread. 