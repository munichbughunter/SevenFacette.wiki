# Introduction

This first part of the reference documentation is a high-level overview of 7Facette for Apache Kafka and the underlying concepts and some code snippets that can help you get up and running as quickly as possible.
The 7Facette Kafka implementation contains one class each for the overall functionality for reading and writing from and to Kafka topics.

# Quick Tour - Configuration and Initialization

This is the five-minute tour to get started with 7Facette for Kafka.

Prerequisites: You must install and run Apache Kafka. 
Then you must grab the 7Facette core module. 
The easiest way to do that is to declare a dependency in your build tool. The following example shows how to do so with Gradle:

```JVM
implementation("de.p7s1.qa:sevenfacette-jvm:core:0.1.0")
```

# Compatibility

This quick tour works with the following versions:

* Apache Kafka Clients 2.0.0
* Minimum Java version: 8

# Configuration

## KConfig

The KConfig holds the basic Kafka configuration properties.

* bootstrapServer: 'localhost:9092'
* autoOffset: 'earliest' or 'latest'
* maxConsumingTime: 5L - Means the consumer should poll max five seconds for new messages
* saslConfig: default true. You can set it to false 
* saslMechanism: 'SCRAM-SHA-256'
* kafkaUser: 'username'
* kafkaPW: 'password' or 'token'
* kafkaProtocol: 'SASL_SSL' or 'PLAIN_TEXT'

```JVM
KConfig basicKafkaConfig = new KConfig(); 
kafkaConfig.setAutoOffset("AUTO_OFFSET");
kafkaConfig.setBootstrapServer("BOOT_STRAP_SERVER");
kafkaConfig.setMaxConsumingTime(5L);
kafkaConfig.setSaslMechanism("SASL_MECHANISM");
kafkaConfig.setKafkaUser("KAFKA_SASL_USERNAME");
kafkaConfig.setKafkaPW("KAFKA_SASL_PASSWORD");
kafkaConfig.setKafkaProtocol("KAFKA_PROTOCOL");
```

## KTableTopicConfig

The KTableTopicConfig holds the KConfig configuration plus the specific table topic.

* topic: 'topicName'

```JVM
KTableTopicConfig tableTopicConfig = new KTableTopicConfig(kafkaConfig);
tableTopicConfig.setKafkaTopic("INGEST_TOPIC");
```

# Consuming and Producing

## KConsumer

The KConsumer can be created via KTableTopicConfig or directly via the KFactory. Based on the maxConsumingTime (KConfig property) the consumer will poll for records on the defined topic. 

```JVM
KConsumer consumer = tableTopicConfig.createKConsumer(true);

or 

KConsumer consumer = KFactory.createKConsumer(tableTopicConfig, true);
```

When the flag autoStart is set to false you have to start the KConsumer manually. 
```JVM
KConsumer consumer = tableTopicConfig.createKConsumer(false);
consumer.consume();
```

### Get consumed records

The consumer returns KRecords. KRecords holds the consumed data. 
* key of the message
* value of the message
* offset
* partition

The method getMessages() returns all consumed records as ConcurrentLinkedQueue<KRecord>.
```JVM
consumer.getMessages()
```

### Get message count

Returns the count of the consumed messages.
```JVM
consumer.getMessageCount()
```

### Get last message

Returns the last consumed message as String. 
```JVM
consumer.getLastMessage()
```

### Wait for message

The consumer is running in a coroutine that means your testing code will not be blocked. To get a point where you wanna have your messages you can wait for the message. The consumer will check if there are messages and returns true or false. Here the consumer will wait max 5 seconds for the messages. After that it will stop consuming.

```JVM
consumer.waitForMessage(5000)
```

## KProducer

The KProducer provides a single method for sending new messages to a previously configured Kafka topic. It can also be created via KTableTopicConfig or directly via the KFactory.  

```JVM
KProducer autoFlushProducer = producerTableConfig.createKProducer(true);

or 

KProducer myProducer = KFactory.createKProducer(producerTableConfig, true); 
```

When the flag autoSend is set to false you have to flush the KProducer manually. 
```JVM
KProducer manualFlushProducer = producerTableConfig.createKProducer(false);
manualFlushProducer.send("My cool test message");
manualFlushProducer.flush()

or with autoSend true

KProducer autoFlushProducer = producerTableConfig.createKProducer(true);
autoFlushProducer.send("My cool test message");
```
