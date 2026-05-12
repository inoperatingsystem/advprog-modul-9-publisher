# Tutorial 8 (Subscriber)

Julius Albert Wirayuda  
2406425792

## How much data your publisher program will send to the message broker in one run?

In one run, the publisher program will send 5 messages to the broker.

## The url of: “`amqp://guest:guest@localhost:5672`” is the same as in the subscriber program, what does it mean?

It means both programs are using the **same RabbitMQ server endpoint**. So the publisher sends messages to that broker, and the subscriber reads messages from that same broker. Because the URL is identical (`amqp://guest:guest@localhost:5672`), they are in the same messaging environment, with the same credentials and the same server address/port.

![RabbitMQ UI](images/screenshot_rabbitmq.png)

### Publisher Ran once
![Ran Once](images/screenshot_rabbitmq_once.png)

### Publisher Terminal
![Publisher Terminal](images/screenshot_terminal_publisher.png)

### Subscriber Terminal
![Subscriber Terminal](images/screenshot_terminal_subscriber.png)

### Publisher Ran Repeatedly (Twice)
![Ran Twice](images/screenshot_terminal_subscriber.png)

## How the spike got to do with running the publisher?
The spiker happends because the publisher sends messages in a short burst, not continuously.
In this progran `publish_event` is called multiple times back-to-back, so RabbitMQ receives several messages almost at once. On the Overview graph, that appears as a sharp increase (spike) in message rate. After the publisher finishes, traffic drops again, so the graph goes back down.
