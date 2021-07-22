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

After that we need to create our first messenger to receive messages at a specific channel.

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

## How to subscribe a channel

```java
messenger.createDao().subscribe("::chat", new ChatSubscribe());
```

---

## How to publish

To publish a value into a channel, you should use the DAO in the Messenger

```java
messenger.createDao().publish("MY_MESSAGE", "::chat")
```

This message will be sent to the Chat channel, previously defined as "::chat" on ChatSubscribe and the things inside onMessage method will execute.
