
Important Concepts in Kafka

1. Producer - Sends message to kafka broker to particular topic
2. Consumer - recieves message from kafka broker based on the topic
3. Broker - Nothing but brokers
4. Cluster - Groups of Brokers, group of computer sharing the workload
5. Topic - Unique name for stream (Group of messages/data)
6. Partition - Data might be huge, broker break topic and distribute in the cluster
7. Offset - Sequence number for message - Sequence Number cant be changed.

** If you need to locate message 
Topic Name -- Partition Number -- Offset  

8. Consumer Group - Group of Consumer. Ex : Metro Billing Counter, Billing person pushes the bill to kafka cluster, consumer group divides the work and updates the data.

https://www.youtube.com/watch?v=WY01b63KS70&index=5&list=PLkz1SCf5iB4enAR00Z46JwY9GGkaS2NON
