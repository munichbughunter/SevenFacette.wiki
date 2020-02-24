Overview

7Facette offers an easy to use interface for reading (via polling) and writing directly from and to Kafka topics. These two functionalities are provided by the classes KafkaConsumer and KafkaWriter in the de.p7s1.stargate.sgcommon.kafka package.


Architecture

The Facette Kafka module contains one class each for the overall functionality for reading and writing from and to Kafka topics.

KafkaConsumer

The KafkaConsumer implements the Kafka MessageListener class and is therefore able to hook into the KafkaListener. This means that the KafkaConsumer is automatically called, each time a new message appears on the specified Kafka topic.


KafkaProducer

The KafkaProducer provides a single method interface for sending new messages to a previously configured Kafka topic.


Examples
KafkaConsumer

To initialize the KafkaConsumer , the related topic name has to be provided in the constructor call: 
```kotlin
```


In order to receive a new Kafka message, the KafkaConsumer object has to be configured properly. The consumer expects an expecected message count (> 0), a valid search pattern, a stream index and the maximum wait time for the new message: 



To assure that the consumer is on the last offset, call the reset() method of the consumer.

Assert the Kafka topic for new messages with the related hasMessage() method: 



Finally retrieve the last or all new messages with the following interface calls: 


