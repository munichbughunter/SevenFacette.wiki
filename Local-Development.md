# Docker container for a single node Kafka broker

After the following this page it should be possible to bring up a dockerized Kafka broker and run some easy tests. 

## How to bring up the container using the compose file? 

1. Clone [this repo](https://github.com/authorjapps/zerocode-docker-factory)
2. Go to the zerocode-docker-factory/compose dir in a terminal window
3. Run the following command: docker-compose -f kafka-single-node-yml up -d

This brings up both Zookeeper and Kafka server/broker

## How to check the status of Kafka and Zookeeper?

When you run the command docker ps you should see something like the following
 
```
docker ps
CONTAINER ID  IMAGE                             PORTS                          NAMES
4e2d04972db8  confluentinc/cp-kafka:5.0.1       0.0.0.0:9092->9092/tcp         compose_kafka_1
825a1c3bc048  confluentinc/cp-zookeeper:5.0.1   2181/tcp, 2888/tcp, 3888/tcp   compose_zookeeper_1


Note-
See under the "NAMES" column(right hand ride) above, for `compose_kafka_1` as container name
and the "PORTS" column to see which port the container is listening to for the external listners.
```

## Verify the port has been exposed outside docker container

To make sure that the Kafka broker is running and the port 9092 has exposed to external client outside the docker run the following command: 

```
nc -vz localhost 9092

You should get an answer like this: 

Connection to localhost port 9092 [tcp/XmlIpcRegSvc] succeeded!

Note: If a port is not exposed, you will get the following message: 

nc: connectx to localhost port 9093 (tcp) failed: Connection refused
nc: connectx to localhost port 9093 (tcp) failed: Connection refused
```

## Verify that a message can be produced to and consumed from a topic

First we will verify that we can produce a message manually by hand.
For that go into the container

`
docker exec -it compose_kafka_1 bash
root@4e2d04972db8:/#
`

Now you can produce a message to a topic, here we use a topic with the name test

`
echo "test-XYZ" | kafka-console-producer --broker-list kafka:29092 --topic test
If you see no error means, it might been produced correctly

If you see the following warning you can ignore them and try to send the message again: 
>[2020-10-14 06:55:10,290] WARN [Producer clientId=console-producer] Error while fetching metadata with correlation id 1 : {test=LEADER_NOT_AVAILABLE} (org.apache.kafka.clients.NetworkClient)
`

For consuming a message from a topic, like test

`
root@4e2d04972db8:/# kafka-console-consumer --bootstrap-server kafka:29092 --topic test --from-beginning
test-XYZ

Press Ctrl+c to stop this process and come to the command prompt
`

## Bring down the containers once you are done with your testing

`
docker-compose -f kafka-single-node.yml down
`
