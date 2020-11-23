Before we talk about Queue families, we first need to talk about Queues

A queue a is a essentially a list that contains command buffers that are executed in order
Example (event queue)
Event>|event3|event2|event1|>EventParser>EventCallback

A queue family is just a kind of queue.

Think about it like this:
Think of a Queue families as a set or array of queues. 