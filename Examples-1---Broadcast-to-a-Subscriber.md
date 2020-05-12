**Java Code:**
```java
package org.i2.messaging.tutorials.tutorial1;

import org.i2.messaging.MessageBus;
import org.i2.messaging.Subscribe;

public class Example1 {

	final static MessageBus messageBus = MessageBus.getMessageBus("org.i2.messaging.examples");

	public Example1() {
		messageBus.subscribe(this);

		messageBus.post("Hello World");
	}

	@Subscribe
	public void handler(String message) {
		System.out.println("message=" + message);
	}

}
```
**Output:**
```
Hello World
```