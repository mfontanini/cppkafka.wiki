Configuration objects allow easily configuring your consumers/producers. They allow setting parameters on _librdkafka_'s configuration handles while allowing to use types such as integral values, strings and bools as values.

Example:

```c++
// Build a configuration to be used on e.g. a consumer/producer
Configuration config = {
    { "metadata.broker.list", "kafka-server:9092" },
    { "enable.auto.commit", false },
    { "queue.buffering.max.ms", 50 }
};

// Build a topic configuration
TopicConfiguration topic_config = {
    { "auto.offset.reset", "smallest" }
};

// Now configure it to be the default topic config
config.set_default_topic_config(topic_config);
```