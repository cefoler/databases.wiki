# Redis and Channel creation

Creating the RedisProvider instance and connecting

```
redisProcessor.connect(new PropertiesBuilder()
   .with("hostname", "MY_REDIS_HOSTNAME")
   .with("port", "3301")
   .with("password", "MY_REDIS_PASSWORD")
   .wrap(),
   true
);
```

If your Redis doesn't have a password, put 'false' in the credentials field.

---

After that, to create our JedisPubSub and automatically register it, we should extend a class with the JedisPubSub and also
add our Channel annotation.

In the field "name", you should put the name of the channel you want, this will be used later to find the channel value to publish in a channel.


In the field "value", you should put the Redis channel value for that channel.

```
@Channel(name = "Chat", value = "::chat")
public class ChatPubSub extends JedisPubSub {

    @Override @SneakyThrows
    public void onMessage(final String channel, final String message) {
        if (!channel.equals(CHAT_CHANNEL.getChannel())) return;
        // do your thing
    }

}
```

After that, your PubSub will be automatically registered to Jedis and when a message is sent to that channel, it will go there.

---

## How to publish

To publish a value into a channel, you should use the method in the RedisProvider class

```

redisProvider.publish("MY_MESSAGE", "Chat");

This message will be sent to the Chat channel, previously defined as "::chat" on ChatPubSub
If the channel mentioned doesn't exists, it will return and nothing is going to happen from that method.
