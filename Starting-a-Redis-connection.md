# Messenger and Channel creation

Here we can see how to proceed with the creation of the Messenger connection with our credentials.

**Types of drivers**:
```
Redis: "REDIS"
RabbitMQ: "RABBIT"
KAFKA: "KAFKA"
```

```java
private Messenger messenger;

public void load() {
  this.messenger = MessengerFactory.getInstance().start(DataBuilder.create()
        .with("driver", "REDIS")
        .with("hostname", "REDIS_HOSTNAME")
        .with("port", "REDIS_PORT")
        .with("password", "REDIS_PASSWORD")
      );
}
```

---

After that, to create a channel and automatically register, we should add the annotation "Subscribe" to our class
In the field "value", you should put the channel name that will be on the messenger.

Here for example, we use Redis:
```java
public final class ChatMessenger implements Listener {

    @Override @SneakyThrows
    public void onMessage(final String channel, final String message) {
        if (!channel.equals("::chat") {
          return;
        } 

        // do your thing
    }

}
```

After that, your channel will be automatically registered to Messenger and when a message is sent to that channel, it will go there and that class will handle it.

---

## How to publish

To publish a value into a channel, you should use the DAO in the Messenger

```java
messenger.createDao().publish("MY_MESSAGE", "::chat")
```

This message will be sent to the Chat channel, previously defined as "::chat" on ChatSubscribe and the things inside onMessage method will execute.

## How to subscribe a channel

```java
messenger.createDao().subscribe("::chat", new ChatSubscribe());
```
