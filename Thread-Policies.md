A very powerful feature of **I2 Messaging**, is how messages are dispatched to their subscribers. 

The `ThreadPolicyManager` manages thread related policies on a per domain basis. Another words, every domain has its own `ThreadPolicyManager` which works independently of any other domain's thread policies.

**Table of Thread Policies**
|Policy|Default|To Enable|Description|
|:------:|-------|:---------:|-----------|
|CURRENT|**enabled**|*always enabled*|message will be dispatched using the same thread where the `MessageBus.post*()` is invoked|
|DISPATCH|disabled|`enableDispatchThreadPolicy()` `disableDispatchThreadPolicy()`|all messages by default are sent on a dedicated *dispatch* thread|
|MAIN|disabled|`attachMainThreadDispatcher()`|depending on the framework, the framework attaches the domain's `ThreadPolicyManager` to the main thread|
|POOL|disabled|`enableThreadPoolPolicy()` `disableThreadPoolPolicy()`|a pool `ExecutorService` is allocated and messages are dispatched over the services in different threads|
|CUSTOM|disabled|`enableCustomThreadPolicyUsing()` `disableCustomThreadPolicy()`|a policy that is reserved for user's own custom thread policy by supplying the implementation of `ThreadPolicyDispatcher` interface|

By default all policies are usable, even when not *enabled*, as all policies default to `ThreadPolicy.CURRENT`, including the *custom* policy. Once a policy is enabled, its behavior changes according to the general contract for that policy type. When a policy is disabled, it reverts back to the default `ThreadPolicy.CURRENT`. 

**Note:** the builtin policy `CURRENT` can not be disabled, also it is guaranteed that all other policies will also default to `CURRENT` if a particular policy is unavailable or disabled.