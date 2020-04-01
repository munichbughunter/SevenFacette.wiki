In Kafka, each topic is divided into a set of logs known as partitions.  
Producers write to the tail of these logs and consumers read the logs at their own pace. 
7Facette offers an easy to use interface for consuming and producing directly from and to Kafka topics. These two functionalities are provided by the classes KConsumer and KProducer. 