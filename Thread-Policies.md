A very powerful feature of **I2 Messaging** how messages are dispatched to their subscribers. 

The `ThreadPolicyManager` manages how messages are dispatched to subscribers. By default, all dispatching is done on the `ThreadPolicy.CURRENT` thread. 