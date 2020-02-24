Overview

7Facette offers an easy to use interface for reading (via polling) and writing directly from and to Kafka topics. These two functionalities are provided by the classes KConsumer and KProducer.

KConsumer

The KConsumer implements the Kafka MessageListener class and is therefore able to hook into the KafkaListener. This means that the KafkaConsumer is automatically called, each time a new message appears on the specified Kafka topic.


KProducer

The KProducer provides a single method interface for sending new messages to a previously configured Kafka topic.


Examples
KConsumer

To initialize the KConsumer , the related topic name has to be provided in the constructor call