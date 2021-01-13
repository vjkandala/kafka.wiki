Apache Kafka - https://www.youtube.com/watch?v=7kGA-Aa72qc&list=PLd8alL65M1GYULTFoqPE3eb_DpdNkgJlV&ab_channel=TrieTreeTechnologies
* -> Mainly used for Transfering Data
* -> Discovered by LinkedIn and developed using Java and Scalability
* -> Universal Pipeline/Distributed Stream Platform
* -> Follows Publisher and Subscriber model stream of records 
* -> Store streams of records during fault tolarent way 
* -> Stream Processing  - Transform / Modify 
* -> Real time Processing 
* -> Message System -> Queuing/ Publisher & Subscriber
* -> Stream Processing -> Transform or Modify 
* -> Storage System -> 7 Days Kafka will store data in topic 

Key Concepts : 

* -> Single Machine 
* -> Cluster -> Collection of Kafka Brokers/Server
* -> Records/Data - Key,value,Timestamp
* -> Topics - Collection of Data or Records 
* -> Partition - 
* -> OffSet 

Features : 
* -> Security - Between stealing the data eg : Bank Transaction OTP.
* -> Reliable - No Message Loss and Message order is important. 
* -> Speed - 
* -> Availability - No system down
* -> Scalability - Increase/Decrease the instances running in server 
* -> Performance 
* -> Durability

Competetior 
* -> AMQ Protocal 
* -> RabitMQ - Ayschnornous 
* -> JMS - 
* -> Amazon Kinesis - Mainly designed  
* -> ActiveMQ - Under Apache developed using Java
* -> IBM MQ - Paid above all are opensource

Security in Kafka 
* -> Message Level
* -> System Level
* -> SSL
 
Topics : Its Like Database Table 

* -> Particular Stream of Data 
* -> Identified by Name 
* -> We can create any number of topics 

Partitions : 
* -> Topics will be split in Partioned 
* -> Partition should be specified during topic creation, and starts with Zero
* -> Randomly assigned to partition if not specified, Different way to send to partition also 

Offset : 
* -> Every Message within the Partition will have unique Offset Id.
* -> Every Partition will have OffSet Id.

Broker : 
-> 1 broker for 1 Server 
-> Broker will be identified by the number 

Topic Replication Factor always > 1 . 

Leader for Partition 
* -> Leader is selected by ZooKeeper 
* -> ISR -> InSync Replication - Mainly used in Configuration 

Producers and Message Key :

* -> Producing write the data to topic 
* -> Acknowledgement is provided when send to topic in the broker (acks)
* -> if acks = 0, there will data loss
* -> if acks = 1(default) producer waits for acks from leader - Mininal Data loss
* -> if(acks= all) -> acknowledge should come from leader and replicas - No Data Loss


Consumer and Consumer Groups :
* -> Reads the data from topic 
* -> Consumer knows which broker to read the data 
* -> Consumer will read the message sequentially, cant jump to Offset 7 in the same partition but different partition it can read

Consumer OffSet and 
* -> Consumer from consumer group got disconnected then consumer Offset it will insert i mean till where it inserted 

Delivery Symantics : 
* Atmost Once ->  Data Loss might be there 
* Atleast Once -> No Data Loss, without processing it will not insert in the consumer offset  
* Exact Once -> Kafka to Kafka application it workds

Kafka Server - Bootstrap Server, if you connect to one server it means you are connected to all servers 
Kafka Client(metadata) - It stores hostname, server ip adress using this Producer and consumer connect to kafka server 

Zookeeper - 
* -> Manage all the broker
* -> Leader election with the help of Zookeeper  
* -> Sends notification to kafka if topic is down or any changes are made 

Kafka wont work without zookeeper, first start zookeeper then Kafka 

https://www.confluent.io/blog/apache-kafka-spring-boot-application/
@KafkaTemplate - autowired
kafkaTemplate.send(TOPIC,message)

@KafkaListener(topic="",groupId="group_Id")

TechPrime
https://github.com/TechPrimers/spring-boot-kafka-producer-example
https://github.com/TechPrimers/spring-boot-kafka-consumer-example - check config where we can send Object

Create A topic
https://medium.com/@TimvanBaarsen/programmatically-create-kafka-topics-using-spring-kafka-8db5925ed2b1

  

 


